# CPython JIT 执行路径顺序图

本文档详细描述 CPython 从解释执行进入 JIT 路径，以及从 JIT 路径 deopt 回解释执行的完整流程。

---

## 1. 概述

CPython 的执行分为两个层级：
- **Tier 1**：自适应解释器（Adaptive Interpreter），执行特化的字节码
- **Tier 2**：JIT 编译器，执行优化后的微操作（micro-ops, uops）

---

## 2. 完整执行路径顺序图

```mermaid
sequenceDiagram
    autonumber
    participant User as 用户代码
    participant T1 as Tier 1 解释器
    participant Counter as 计数器
    participant Opt as 优化器
    participant Exec as Executor
    participant JIT as JIT编译器
    participant T2 as Tier 2 执行器

    rect rgb(230, 240, 255)
        Note over User, T1: 阶段一: 解释执行与热点检测
        User->>T1: 调用函数
        T1->>T1: 执行字节码循环
        T1->>Counter: 检查 JUMP_BACKWARD 计数器
        Counter-->>T1: 计数器递增
        Counter-->>T1: 达到阈值,标记热点
    end

    rect rgb(255, 245, 230)
        Note over Opt, Exec: 阶段二: 优化与编译
        T1->>Opt: _PyOptimizer_Optimize(frame, instr)
        Opt->>Opt: 收集 trace
        Opt->>Opt: 字节码展开为 uops
        Opt->>Opt: 数据流分析与优化
        Opt->>Exec: 创建 Executor
        
        alt JIT模式
            Exec->>JIT: _PyJIT_Compile
            JIT->>Exec: 设置 jit_code
        else 解释器模式
            Note right of Exec: jit_code = NULL
        end
        
        Exec-->>Opt: 返回 executor
        Opt-->>T1: 返回 executor
    end

    rect rgb(230, 255, 230)
        Note over T1, T2: 阶段三: 安装与执行
        T1->>T1: 替换为 ENTER_EXECUTOR
        T1->>Exec: 存储 executor
        
        alt jit_code != NULL
            T1->>T2: GOTO_TIER_TWO
            T2->>T2: 执行机器码
        else jit_code == NULL
            T1->>T2: GOTO_TIER_TWO
            T2->>T2: switch执行uops
        end
    end

    rect rgb(255, 240, 245)
        Note over T2: 阶段四: Deopt处理
        T2->>T2: 执行uop循环
        
        alt _CHECK_VALIDITY失败
            T2->>T1: 返回Tier1
        else _DEOPT触发
            T2->>T1: GOTO_TIER_ONE
        else _EXIT_TRACE
            T2->>Exec: 检查exit
            alt executor存在
                Exec->>T2: 跳转新executor
            else 需要创建
                Exec->>Opt: 优化
                Opt-->>Exec: 新executor
                Exec->>T2: 继续
            else 返回Tier1
                Exec->>T1: GOTO_TIER_ONE
            end
        end
    end

    T1->>T1: 继续执行
    T1->>User: 函数返回
```

---

## 3. 关键数据结构

### 3.1 Executor 对象

```c
typedef struct _PyExecutorObject {
    PyObject_VAR_HEAD
    const _PyUOpInstruction *trace;  // uop 序列
    _PyVMData vm_data;               // VM 使用的数据
    uint32_t exit_count;             // 退出点数量
    uint32_t code_size;              // 代码大小
    size_t jit_size;                 // JIT 代码大小
    void *jit_code;                  // JIT 编译后的代码指针
    void *jit_side_entry;            // 侧入口
    _PyExitData exits[1];            // 退出点数组
} _PyExecutorObject;
```

### 3.2 微操作指令

```c
typedef struct {
    uint16_t opcode:15;    // 操作码
    uint16_t format:1;     // 格式类型
    uint16_t oparg;        // 操作数
    union {
        uint32_t target;   // 跳转目标
        struct {
            uint16_t jump_target;   // 正常跳转目标
            uint16_t error_target;  // 错误跳转目标
        };
    };
    uint64_t operand0;     // 缓存条目 0
    uint64_t operand1;     // 缓存条目 1
} _PyUOpInstruction;
```

### 3.3 退出点数据

```c
typedef struct {
    uint32_t target;                  // 目标字节码偏移
    _Py_BackoffCounter temperature;   // 温度计数器
    struct _PyExecutorObject *executor;  // 链接的 executor
} _PyExitData;
```

---

## 4. Tier 切换宏定义

### 4.1 GOTO_TIER_TWO

```c
#ifdef _Py_JIT
#define GOTO_TIER_TWO(EXECUTOR)                        \
do {                                                   \
    OPT_STAT_INC(traces_executed);                     \
    _PyExecutorObject *_executor = (EXECUTOR);         \
    tstate->current_executor = (PyObject *)_executor;  \
    jit_func jitted = _executor->jit_code;             \
    Py_INCREF(_executor);                              \
    next_instr = jitted(frame, stack_pointer, tstate); \
    Py_DECREF(_executor);                              \
    frame = tstate->current_frame;                     \
    stack_pointer = _PyFrame_GetStackPointer(frame);   \
    if (next_instr == NULL) {                          \
        next_instr = frame->instr_ptr + 1;             \
        JUMP_TO_LABEL(error);                          \
    }                                                  \
    DISPATCH();                                        \
} while (0)
#else
#define GOTO_TIER_TWO(EXECUTOR) \
do { \
    OPT_STAT_INC(traces_executed); \
    _PyExecutorObject *_executor = (EXECUTOR); \
    tstate->current_executor = (PyObject *)_executor; \
    next_uop = _executor->trace; \
    assert(next_uop->opcode == _START_EXECUTOR); \
    goto enter_tier_two; \
} while (0)
#endif
```

### 4.2 GOTO_TIER_ONE

```c
#define GOTO_TIER_ONE(TARGET)                                         \
    do                                                                \
    {                                                                 \
        tstate->current_executor = NULL;                              \
        next_instr = (TARGET);                                        \
        OPT_HIST(trace_uop_execution_counter, trace_run_length_hist); \
        _PyFrame_SetStackPointer(frame, stack_pointer);               \
        stack_pointer = _PyFrame_GetStackPointer(frame);              \
        if (next_instr == NULL)                                       \
        {                                                             \
            next_instr = frame->instr_ptr + 1;                        \
            goto error;                                               \
        }                                                             \
        DISPATCH();                                                   \
    } while (0)
```

---

## 5. Deopt 触发条件

```mermaid
graph TB
    subgraph 类型相关
        A1[类型版本不匹配]
        A2[类型被修改]
    end
    
    subgraph 命名空间相关
        B1[全局变量修改]
        B2[内置函数修改]
    end
    
    subgraph 执行器相关
        C1[Executor无效]
        C2[Executor变冷]
    end
    
    subgraph 运行时事件
        D1[信号/中断]
        D2[异常发生]
    end

    A1 --> DEOPT[_DEOPT]
    A2 --> INV[无效化]
    B1 --> INV
    B2 --> INV
    C1 --> DEOPT
    D1 --> DEOPT
    D2 --> ERROR[_ERROR_POP_N]
    INV --> C1

    style DEOPT fill:#ffcdd2
```

---

## 6. 执行流程状态图

```mermaid
stateDiagram-v2
    [*] --> Tier1: 函数调用
    
    Tier1 --> Tier1: 执行字节码
    Tier1 --> Optimizer: 热点检测
    
    Optimizer --> Executor: 创建executor
    Executor --> Tier2: 进入执行
    
    Tier2 --> Tier2: 继续执行
    Tier2 --> Tier1: _DEOPT
    Tier2 --> SideExit: _EXIT_TRACE
    
    SideExit --> Tier2: executor存在
    SideExit --> Tier1: 返回Tier1
    
    Tier1 --> [*]: 函数返回
```

---

## 7. 关键代码路径

### 7.1 热点检测

```c
if (backoff_counter_triggers(counter)) {
    _PyOptimizer_Optimize(frame, instr, &executor, chain_depth);
}
```

### 7.2 _DEOPT 执行

```c
case _DEOPT: {
    GOTO_TIER_ONE(_PyFrame_GetBytecode(frame) + CURRENT_TARGET());
    break;
}
```

### 7.3 _EXIT_TRACE 执行

```c
case _EXIT_TRACE: {
    _PyExitData *exit = (_PyExitData *)CURRENT_OPERAND0();
    _Py_CODEUNIT *target = _PyFrame_GetBytecode(frame) + exit->target;
    
    if (exit->executor && !exit->executor->vm_data.valid) {
        exit->temperature = initial_temperature_backoff_counter();
        Py_CLEAR(exit->executor);
    }
    
    if (exit->executor == NULL) {
        if (!backoff_counter_triggers(exit->temperature)) {
            exit->temperature = advance_backoff_counter(exit->temperature);
            GOTO_TIER_ONE(target);
        }
    }
    GOTO_TIER_TWO(exit->executor);
    break;
}
```

---

## 参考资料

- [CPython JIT 内部文档](https://github.com/python/cpython/blob/main/InternalDocs/jit.md)
- [Copy-and-Patch Compilation](https://arxiv.org/abs/2011.13127)
- [PyCon 2024: Building a JIT compiler for CPython](https://www.youtube.com/watch?v=kMO3Ju0QCDo)
