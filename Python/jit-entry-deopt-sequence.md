# CPython 从解释执行进入 JIT 以及 deopt 的顺序图

本文基于当前仓库的实现，聚焦 `_Py_JIT` 打开的构建：Tier 1 字节码解释器如何进入 executor/JIT，以及 executor 运行中如何因为 side exit、guard miss 或 executor 失效而回到 Tier 1。图里同时画出“首次生成 executor”和“后续直接命中 `ENTER_EXECUTOR`”这两类入口。

> 严格说，`_DEOPT` / `_EXIT_TRACE` 是 Tier 2 uop 语义；在 `_Py_JIT` 构建下，JIT 机器码是按同一条 uop trace 生成的，所以图中把它们作为 JIT 的语义回退点来描述，而不是说 JIT 运行时真的进入了 `Python/executor_cases.c.h` 的 C switch。

```mermaid
sequenceDiagram
    autonumber
    participant T1 as "Tier 1 eval loop"
    participant Site as "Hot bytecode site"
    participant Optimizer as "_PyOptimizer_Optimize"
    participant Exec as "_PyExecutorObject"
    participant JIT as "_PyJIT_Compile"
    participant MC as "JIT machine code"
    participant Inv as "Invalidation and cleanup"

    T1->>Site: 正常解释执行字节码
    alt 首次命中热回边
        Site->>Site: JUMP_BACKWARD 专门化为 JUMP_BACKWARD_JIT
        T1->>Site: _JIT 检查 backoff counter
        alt 还不够热，或优化失败
            Site-->>T1: 留在 Tier 1
        else 足够热
            T1->>Optimizer: _PyOptimizer_Optimize(frame, start, &executor, chain_depth=0)
            Optimizer->>Optimizer: 沿热点路径投影出 uop trace
            Optimizer->>Optimizer: 预先插入 _START_EXECUTOR 和 _MAKE_WARM
            Optimizer->>Optimizer: 在翻译后的 uop 前插入 _CHECK_VALIDITY 和 _SET_IP
            Optimizer->>Optimizer: prepare_for_execution()<br/>把隐式回退点显式化为 _EXIT_TRACE 或 _DEOPT
            Optimizer->>Exec: 分配 executor，填充 trace 和 exits
            Optimizer->>Exec: _Py_ExecutorInit(valid=true, 记录依赖)
            Optimizer->>JIT: _PyJIT_Compile(executor, trace, length)
            JIT->>Exec: 发射 shim 和每条 uop 的 stencil<br/>写回 jit_code / jit_side_entry
            Optimizer->>Site: 将字节码位点改写为 ENTER_EXECUTOR(index)<br/>并存入 code->co_executors
            T1->>MC: GOTO_TIER_TWO(executor)<br/>调用 executor->jit_code(frame, stack_pointer, tstate)
        end
    else 字节码位点早已改写为 ENTER_EXECUTOR
        T1->>Site: 执行 ENTER_EXECUTOR(oparg)
        alt eval breaker 已置位
            Site-->>T1: 暂时绕过 executor<br/>按原始 opcode 留在 Tier 1
        else executor 仍然有效
            T1->>MC: GOTO_TIER_TWO(executor)
        end
    end

    Note over MC: JIT 机器码是从同一条优化后 uop trace 生成出来的。<br/>因此 _DEOPT 和 _EXIT_TRACE 在这里表示“语义上的退出点”，<br/>只是转移实现由机器码承担，而不是进入 C 层的 uop switch。

    MC->>Exec: _MAKE_WARM 将 executor 标记为近期活跃

    loop 守卫成立，假设仍然有效
        MC->>MC: 继续走专门化后的本地机器码快路径
    end

    alt guard miss 或显式 deopt 点被触发
        MC-->>T1: 返回 deopt 目标的 bytecode 指针
        T1->>T1: 从 tstate/current_frame 刷新 frame 与 stack pointer
        T1->>T1: 从该目标重新 DISPATCH，回到 Tier 1
    else 命中 side exit
        alt exit 仍然是冷的
            MC-->>T1: 返回 side-exit 对应的 bytecode 目标
            T1->>T1: 从该目标继续 Tier 1 解释执行
        else exit 已经变热
            T1->>Optimizer: 以 chain_depth + 1 重新优化该 exit 目标<br/>或复用该目标处已有的 executor
            Optimizer->>Exec: 创建或复用 exit->executor
            T1->>MC: 重新进入 exit->executor 对应的 Tier 2 / JIT 路径
        end
    end

    par 依赖失效
        Inv->>Exec: _Py_Executors_InvalidateDependency 或 InvalidateAll
        Exec->>Exec: vm_data.valid = 0<br/>从 code object 脱钩并清空 side-exit executors
    and 冷 executor 清理
        Inv->>Exec: _Py_Executors_InvalidateCold
        Exec->>Exec: 在清理窗口内没有再次被 _MAKE_WARM 的 executor 会被失效
    end

    alt 未来再次来到同一位点，或 side-exit 缓存里看到 stale executor
        T1->>Site: 执行恢复后的原始 opcode<br/>或命中 executor 内部的 _CHECK_VALIDITY
        Site-->>T1: 绕过旧 executor，留在 Tier 1
        T1->>Optimizer: 若该位点之后再次变热，再重新优化
    else executor 仍然有效且保持热点
        T1->>MC: 再次进入同一个 JIT executor
    end
```

## 图例与边界条件

- JIT 入口实际有两类：
  - `JUMP_BACKWARD_JIT` 触发 `_JIT`，这是“首次把热回边编成 executor/JIT”的入口。
  - 已被回写成 `ENTER_EXECUTOR` 的字节码位点，这是“后续直接命中 executor/JIT”的入口。
- `prepare_for_execution()` 会把回退语义显式落到 trace 里：
  - 带 `HAS_DEOPT_FLAG` 的点被显式化为 `_DEOPT`
  - 带 `HAS_EXIT_FLAG` 的点被显式化为 `_EXIT_TRACE`
- `deopt` 和 `invalidate` 不是一回事：
  - `deopt` 是“当前这次执行”从优化路径回到 Tier 1。
  - `invalidate` 是“这个 executor 以后不能再被当成有效假设使用”，下次命中要绕过它或重新优化。
- `_CHECK_VALIDITY` 是 trace 中反复插入的动态闸门；依赖失效后，运行中的 executor 会在这些检查点回退，而已经挂到字节码上的 executor 也会在失效时被从 code object 脱钩。
- 对于 `_Py_JIT` 关闭的构建，同一条 uop trace 会交给 Tier 2 uop 解释器执行；语义上的 `_DEOPT` / `_EXIT_TRACE` 相同，但切换实现不是 `executor->jit_code(...)`。

## 源码锚点

- 热回边触发 `_JIT`，以及 `ENTER_EXECUTOR` 入口：`Python/bytecodes.c:2901-3000`
- 真正从 Tier 1 调到 `executor->jit_code(...)`：`Python/ceval_macros.h:365-385`
- trace 构建时插入 `_START_EXECUTOR`、`_MAKE_WARM`、`_CHECK_VALIDITY`、`_SET_IP`：`Python/optimizer.c:594-659`
- 将隐式 exit/deopt 显式化为 `_EXIT_TRACE` / `_DEOPT`：`Python/optimizer.c:1049-1073`
- executor 创建、初始化、JIT 编译：`Python/optimizer.c:1200-1249`
- JIT 代码生成并写回 `jit_code` / `jit_side_entry`：`Python/jit.c:486-567`
- side exit、validity 检查、`_DEOPT` 的 Tier 2 语义对应：`Python/executor_cases.c.h:6958-7132`
- executor 失效、从 code object 脱钩、全量失效：`Python/optimizer.c:1496-1588`
- 冷 executor 清理：`Python/ceval_gil.c:1402-1405` 与 `Python/optimizer.c:1591-1618`
