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

可以把这张图理解成"先在解释器里观察热点，再把热点路径抬升到 JIT 执行，如果假设失效就退回解释器"的循环。

### 阶段一：Tier 1 解释执行与热点检测

- 步骤一：程序启动后始终在 Tier 1 解释器中执行字节码，同时积累热点信息。
- 步骤二：如果位点不够热，控制流继续留在 Tier 1，不触发任何优化。
- 步骤三：一旦位点变热，Tier 1 调用 `_PyOptimizer_Optimize()` 启动优化流程。

### 阶段二：优化与 JIT 编译

- 步骤四：优化器从热点起点出发，投影出一条偏向热点路径的 uop trace。
- 步骤五：优化器创建 `_PyExecutorObject` 作为热点路径的运行载体。
- 步骤六：优化器调用 `_PyJIT_Compile` 编译 trace，生成 `jit_code` 并改写字节码位点为 `ENTER_EXECUTOR`。
- 步骤七：Tier 1 通过 `GOTO_TIER_TWO` 进入 JIT，在假设成立时持续执行专门化的快路径。

### 阶段三：退出 JIT 的三种情况

- 步骤八（guard miss / 显式 deopt）：JIT 检测到假设失效，返回 bytecode 目标，Tier 1 恢复解释执行。
- 步骤九（side exit 变热）：先退回 Tier 1，若退出路径变热则重新优化并再次进入 JIT。
- 步骤十（executor 失效）：executor 被淘汰，回到 Tier 1 执行，后续若再次变热则重新优化

## 一句话区分

- `deopt`：当前这一次执行从优化路径退回 Tier 1。
- `side exit`：走到了主 trace 之外的另一条路径，先退回 Tier 1，必要时再单独优化这一支。
- `invalidation`：旧 executor 以后不该再用了，不是只影响当前这一次，而是影响后续再次命中这个位点时的执行路径。
