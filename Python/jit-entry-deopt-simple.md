# CPython 进入 JIT 与 deopt 的简化顺序图

这个版本保留“顺序图”形式，但只画主干路径。

原版详细顺序图见：[jit-entry-deopt-sequence.md](/mnt/d/code/cpython/Python/jit-entry-deopt-sequence.md)

```mermaid
sequenceDiagram
    autonumber
    participant T1 as "Tier 1 eval loop"
    participant Optimizer as "_PyOptimizer_Optimize"
    participant Executor as "_PyExecutorObject"
    participant JIT as "_PyJIT_Compile / jit_code"

    T1->>T1: 正常解释执行字节码
    alt 位点还不够热
        T1->>T1: 继续留在 Tier 1
    else 位点变热
        T1->>Optimizer: _PyOptimizer_Optimize(frame, start, &executor, ...)
        Optimizer->>Executor: 构造 uop trace 并创建 executor
        Optimizer->>JIT: 编译 trace，生成 jit_code
        Optimizer->>T1: 把字节码位点改写为 ENTER_EXECUTOR
        T1->>JIT: 通过 GOTO_TIER_TWO 进入 JIT
    end

    loop 假设持续成立
        JIT->>JIT: 执行专门化后的快路径
    end

    alt guard miss 或显式 deopt
        JIT-->>T1: 返回 deopt 对应的 bytecode 目标
        T1->>T1: 回到 Tier 1 继续执行
    else side exit 变热
        JIT-->>T1: 先回到 side-exit 对应的 bytecode 目标
        T1->>Optimizer: 对 side exit 目标再次优化
        Optimizer->>Executor: 创建或复用新的 executor
        T1->>JIT: 再次进入 JIT
    else executor 失效或被冷清理
        JIT-->>T1: 不再继续沿用旧 executor
        T1->>T1: 恢复为 Tier 1 执行
    end
```

## 简化说明

- 这张图只保留四个角色：Tier 1、优化器、executor、JIT。
- “进入 JIT”被压缩成一条主线：变热 -> optimize -> 生成 executor -> 编译 `jit_code` -> `GOTO_TIER_TWO`。
- “退出 JIT”只保留三类最核心情况：
  - guard miss / `_DEOPT`
  - side exit 变热后再优化
  - executor invalidation / 冷清理

## 文字版描述

可以把这张图理解成“先在解释器里观察热点，再把热点路径抬升到 JIT 执行，如果假设失效就退回解释器”的循环。

1. 程序一开始总是在 Tier 1 解释器里执行字节码。此时解释器一边执行，一边积累哪些回边、哪些入口位点比较热。
2. 如果某个位点还不够热，那么什么都不会发生，控制流就一直留在 Tier 1，这对应图里最左边那条“继续留在 Tier 1”的分支。
3. 一旦某个位点变热，Tier 1 就会调用 `_PyOptimizer_Optimize(...)`。优化器会从这个起点出发，按当前收集到的运行信息投影出一条更偏向热点路径的 uop trace。
4. 优化器随后创建一个 `_PyExecutorObject`。你可以把 executor 理解成“这段热点路径的运行载体”：它既保存优化后的 trace，也保存退出信息、依赖信息，以及之后 JIT 编译出来的代码入口。
5. 接着优化器把这条 trace 交给 `_PyJIT_Compile`。如果编译成功，executor 上就会挂上 `jit_code`，同时原来的字节码位点会被改写成 `ENTER_EXECUTOR`，这样后续再走到这里时，就不必重新从头优化了。
6. 当 Tier 1 通过 `GOTO_TIER_TWO` 进入 JIT 之后，只要专门化假设一直成立，比如对象类型、版本标签、缓存条件都没有被破坏，JIT 代码就会持续沿快路径运行。
7. 如果运行时某个 guard 失败，或者命中了显式的 deopt 点，那么 JIT 不再继续硬跑，而是返回一个对应的 bytecode 目标。Tier 1 从这个目标恢复，继续用保守但正确的解释执行方式往下跑。
8. `side exit` 和普通 deopt 很像，都会先回到 Tier 1；区别在于 side exit 表示“主 trace 之外的另一条路径被走到了”。如果这条退出路径后来也变热，解释器会以这个退出目标为起点再次调用优化器，为它生成新的 executor，然后重新进入 JIT。
9. 还有一种退出不是由 guard miss 触发，而是由 executor 自身失效触发。比如依赖对象发生变化，或者 executor 在清理窗口内一直不热，这时旧 executor 会被 invalidation 或冷清理淘汰。之后再执行到相关位点时，就不能继续沿用旧 JIT 路径，而是先回到 Tier 1；如果以后再次变热，再重新优化一次。

## 一句话区分

- `deopt`：当前这一次执行从优化路径退回 Tier 1。
- `side exit`：走到了主 trace 之外的另一条路径，先退回 Tier 1，必要时再单独优化这一支。
- `invalidation`：旧 executor 以后不该再用了，不是只影响当前这一次，而是影响后续再次命中这个位点时的执行路径。
