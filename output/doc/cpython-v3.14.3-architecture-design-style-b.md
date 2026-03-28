# CPython v3.14.3 架构设计说明书
## 方案 B：源码与运行时实现导向版

## 前言

这份文档不是按传统企业模板去“汇报一个系统”，而是按“如何真正读懂并维护 CPython 3.14.3”来组织。它仍然完整覆盖 4+1 视图，但会把重点放在源码地图、生成链、运行时关键数据结构、动态执行场景和阅读路径上。

本文面向三类读者：

- 想快速建立 CPython 架构心智模型的研发工程师。
- 需要做语法、解释器、GC、JIT、自由线程等修改的核心贡献者。
- 需要嵌入、扩展、移植 CPython 的平台与基础设施工程师。

基线版本：`v3.14.3`  
基线提交：`323c59a5e348347be2ce2b7ea55fcb30bf68b2d3`

## 1. 先讲清楚：4+1 在 CPython 里怎么用

### 1.1 从 `design.pdf` 学到的最重要三件事

- 4+1 不是五堆互不相干的图，而是一套“由用例驱动、互相校验”的架构表达方法。
- “+1” 是用例视图，它不引入新的实现部件，而是解释为什么要有后面的逻辑、开发、部署、运行四视图。
- 每个主视图都要服务不同问题：逻辑视图回答“系统怎么分解”，开发视图回答“代码怎么组织”，部署视图回答“怎么交付到平台”，运行视图回答“系统如何活起来”。

### 1.2 CPython 的 4+1 映射

| 视图 | 在 CPython 中的观察对象 |
| --- | --- |
| 用例视图 | 执行脚本、导入模块、嵌入解释器、构建平台版本、支持并发/隔离 |
| 逻辑视图 | 解析器、编译器、代码对象、帧、解释器、对象系统、导入系统、运行时状态 |
| 开发视图 | 顶层目录、生成代码、构建脚本、平台工程、内部头文件与文档 |
| 部署视图 | Unix/Windows/WASM/Android/iOS/嵌入式宿主上的交付形式 |
| 运行视图 | 启动、自举、导入、执行、异常、生成器、GC、Tier 2/JIT、自由线程 |

### 1.3 建议阅读顺序

如果你时间很少，可以按下面的顺序读：

1. `README.rst`
2. `InternalDocs/README.md`
3. `InternalDocs/parser.md`
4. `InternalDocs/compiler.md`
5. `InternalDocs/interpreter.md`
6. `InternalDocs/frames.md`
7. `InternalDocs/code_objects.md`
8. `InternalDocs/garbage_collector.md`
9. `Python/vm-state.md`
10. `Modules/main.c`, `Programs/python.c`, `Python/import.c`

## 2. 用例视图：谁在驱动 CPython 的架构

### 2.1 干系人

| 角色 | 典型诉求 |
| --- | --- |
| Python 应用开发者 | 稳定执行脚本、导入模块、可接受性能、可调试 |
| 扩展开发者 | C API/Stable ABI、模块初始化、并发兼容、内存安全 |
| 嵌入式宿主开发者 | 控制初始化、路径、模块搜索、宿主生命周期 |
| 核心开发者 | 语法演进、性能优化、平台支持、架构整洁性 |
| 平台工程师 | Windows、WASM、Android、iOS 等平台可构建可发布 |

### 2.2 用例关系图

```mermaid
flowchart TD
    actor1["应用开发者"] --> uc1["运行脚本 / REPL / 模块"]
    actor1 --> uc2["导入标准库与扩展模块"]
    actor1 --> uc3["在热循环中获得可接受性能"]

    actor2["扩展开发者"] --> uc4["编写 C 扩展 / Stable ABI 模块"]
    actor2 --> uc5["适配多解释器 / 自由线程"]

    actor3["宿主开发者"] --> uc6["嵌入初始化与执行"]

    actor4["核心开发者"] --> uc7["修改语法与编译链"]
    actor4 --> uc8["优化解释器 / JIT / GC"]
    actor4 --> uc9["维护跨平台构建"]
```

### 2.3 架构驱动场景

这几个场景几乎能解释 CPython 为什么长成现在这样：

- 场景 S1：`python script.py`
  需要入口程序、配置对象、路径解析、自举导入、编译与执行链完整协作。
- 场景 S2：`import some_module`
  需要冻结 importlib、自举导入逻辑、`sys.modules`、内建模块、扩展模块、导入锁。
- 场景 S3：热点循环持续执行
  需要 adaptive interpreter、inline cache、Tier 2 executor、实验性 JIT。
- 场景 S4：第三方系统嵌入 CPython
  需要 `PyConfig`、初始化 API、宿主路径控制和运行期集成边界。
- 场景 S5：同一源码树发布到 Windows、WASM、Android、iOS
  需要可分叉但受控的平台构建架构。

## 3. 开发视图：先看工程是怎么摊开的

### 3.1 源码地图

```mermaid
flowchart LR
    subgraph Frontend["语言前端"]
        G["Grammar/"]
        P["Parser/"]
    end

    subgraph Core["运行时核心"]
        PY["Python/"]
        OBJ["Objects/"]
        INC["Include/"]
    end

    subgraph Modules["模块层"]
        MOD["Modules/"]
        LIB["Lib/"]
    end

    subgraph Engineering["工程与交付"]
        TOOLS["Tools/"]
        DOC["Doc/"]
        INT["InternalDocs/"]
        PCB["PCbuild/"]
        APP["Apple/ Android/ Tools/wasm"]
    end

    G --> P
    P --> PY
    PY --> OBJ
    PY --> MOD
    MOD --> LIB
    TOOLS --> P
    TOOLS --> PY
    DOC --> EngineeringDocs["正式文档与使用说明"]
    INT --> MaintDocs["维护者设计说明"]
```

### 3.2 目录职责

| 目录 | 看什么 | 为什么重要 |
| --- | --- | --- |
| `Grammar/` | `python.gram`, `Tokens` | 语言语法事实源 |
| `Parser/` | `parser.c`, `peg_api.c`, `tokenizer/` | 从 token 到 AST |
| `Python/` | `compile.c`, `flowgraph.c`, `assemble.c`, `ceval.c`, `optimizer.c`, `jit.c` | 编译与解释执行主战场 |
| `Objects/` | `typeobject.c`, `dictobject.c`, `codeobject.c`, `genobject.c`, `obmalloc.c` | 对象模型和内存语义 |
| `Modules/` | `main.c`, `getpath.c`, `_io`, `_ssl`, `_sqlite`, `_interpretersmodule.c` | 启动、平台、扩展、系统接口 |
| `Lib/` | `importlib/`, `site.py`, `test/` | 语言层标准库与 import 行为 |
| `Include/internal/` | `pycore_runtime_structs.h`, `pycore_gc.h`, `pycore_interpframe.h` | 运行时内部结构定义 |
| `Tools/` | `peg_generator`, `cases_generator`, `jit`, `wasm` | 生成链和平台脚手架 |
| `InternalDocs/` | `parser.md`, `compiler.md`, `interpreter.md` 等 | 最有价值的维护者视角说明 |

### 3.3 生成代码链

```mermaid
flowchart TD
    G["Grammar/python.gram"] --> PEG["Tools/peg_generator"]
    PEG --> PARSER["Parser/parser.c"]

    ASDL["Parser/Python.asdl"] --> ASDLGEN["Parser/asdl_c.py"]
    ASDLGEN --> ASTC["Python/Python-ast.c"]
    ASDLGEN --> ASTH["Include/internal/pycore_ast.h"]

    BC["Python/bytecodes.c"] --> CASES["Tools/cases_generator"]
    CASES --> GC["Python/generated_cases.c.h"]
    CASES --> EC["Python/executor_cases.c.h"]
    CASES --> META["pycore_opcode_metadata.h / uop metadata"]

    BOOT["Lib/importlib/_bootstrap*.py"] --> FREEZE["Programs/_freeze_module / frozen modules"]
```

这一条链是理解 CPython 工程组织的关键：很多“源码文件”其实是生成产物，真正应被视为事实源的是语法定义、ASDL、`bytecodes.c` 和 frozen bootstrap 输入。

### 3.4 构建模型

| 平台/模型 | 主入口 | 说明 |
| --- | --- | --- |
| Unix/macOS | `configure` + `Makefile.pre.in` | 标准源码构建主路径 |
| Windows | `PCbuild/build.bat`, `pcbuild.sln` | 解决方案驱动，项目粒度清晰 |
| WASM | `Tools/wasm/wasm_build.py` | Emscripten/WASI 跨编译 |
| Android | `Android/android.py` | build Python + host Python 双阶段 |
| iOS | `python Apple build iOS` | 强制 framework / XCFramework 交付 |

## 4. 逻辑视图：从“目录”提升到“子系统”

### 4.1 一张核心组件图

```mermaid
C4Component
    title CPython Core - Engineering View

    Container(entry, "Entry Layer", "Programs/python.c + Modules/main.c")
    Container_Boundary(core, "CPython Core") {
        Component(pathcfg, "Path & Config Init", "Modules/main.c + getpath.py", "预初始化、路径和配置解析")
        Component(parser, "Parser", "Parser/", "Tokenizer + PEG + AST")
        Component(compiler, "Compiler", "compile.c / flowgraph.c / assemble.c", "AST 到 CodeObject")
        Component(vm, "VM", "ceval.c", "Frame 驱动的字节码执行")
        Component(opt, "Optimizer", "specialize.c / optimizer.c / jit.c", "specialization、executor、JIT")
        Component(obj, "Object Runtime", "Objects/ + gc + obmalloc", "对象、类型、引用、GC")
        Component(imp, "Import System", "import.c + Lib/importlib", "自举与模块加载")
    }

    Rel(entry, pathcfg, "启动")
    Rel(pathcfg, parser, "准备执行环境")
    Rel(parser, compiler, "产生 AST")
    Rel(compiler, vm, "生成并执行 CodeObject")
    Rel(vm, opt, "热点触发")
    Rel(vm, obj, "操作对象")
    Rel(vm, imp, "委托导入")
    Rel(imp, obj, "创建模块和类型对象")
```

### 4.2 子系统说明

#### 4.2.1 语言前端

- `Parser/tokenizer/` 和 `Parser/lexer/` 负责词法与 token 输入。
- `Parser/parser.c` 是由 PEG 生成器生成的 C 解析器。
- PEG 语法动作可直接构造 AST，缩短了“语法规则”和“AST 形状”的距离。

#### 4.2.2 编译器

- `_PyParser_ASTFromString()` / `_PyParser_ASTFromFile()` 形成 AST。
- `_PySymtable_Build()` 先计算作用域和符号表。
- `compiler_codegen()` 生成伪指令序列。
- `_PyCfg_FromInstructionSequence()` 与 `flowgraph.c` 把序列提升为 CFG 并做优化。
- `_PyAssemble_MakeCodeObject()` 负责最终字节码、异常表、位置表和 `PyCodeObject` 封装。

#### 4.2.3 执行引擎

- `PyEval_EvalCode()` 创建执行入口。
- `_PyEval_EvalFrameDefault()` 是默认 frame 执行函数。
- `co_code_adaptive` 允许字节码在运行期带缓存和可变形态。
- 热点由 `JUMP_BACKWARD` 等位置触发 `_PyOptimizer_Optimize()`，生成 executor。

#### 4.2.4 对象与内存

- 所有对象从 `PyObject` 头开始，包含 `ob_refcnt` 和 `ob_type`。
- `Objects/object_layout.md` 说明了 3.13/3.14 时代对象 pre-header 和 inline values 布局。
- GC 以引用计数为主，以循环 GC 清理环；自由线程构建改用不同的 GC 元数据布局。

#### 4.2.5 导入系统

- `Python/import.c` 管理运行时和解释器级 import 状态。
- `Lib/importlib/__init__.py` 优先使用 `_frozen_importlib` 与 `_frozen_importlib_external`。
- `sys.modules` 是模块缓存和去重的中心。
- import lock 避免并发导入得到半初始化模块。

### 4.3 关键数据结构关系

```mermaid
classDiagram
    class PyCodeObject {
        +co_code_adaptive
        +co_exceptiontable
        +co_linetable
        +co_executors
    }

    class Frame {
        +_PyInterpreterFrame
        +localsplus
        +instr_ptr
        +stackpointer
    }

    class ThreadState {
        +current_frame
        +exc_info
    }

    class InterpreterState {
        +imports
        +ceval
        +optimizer
    }

    class RuntimeState {
        +interpreters
        +allocators
        +imports
    }

    class Generator {
        +PyGenObject
        +embedded frame
    }

    PyCodeObject --> Frame : executes as
    Frame --> ThreadState : current in
    ThreadState --> InterpreterState : belongs to
    InterpreterState --> RuntimeState : part of
    Generator *-- Frame : embeds
```

## 5. 运行视图：系统是如何活起来的

### 5.1 场景一：启动并执行脚本

```mermaid
sequenceDiagram
    autonumber
    actor U as 用户
    participant P as Programs/python.c
    participant M as Modules/main.c
    participant C as PyConfig / getpath
    participant I as 初始化阶段
    participant V as ceval.c

    U->>P: python script.py
    P->>M: Py_BytesMain()
    M->>C: 读取 argv / 环境 / pyvenv / ._pth / build dir 线索
    M->>I: _PyRuntime_Initialize + Py_InitializeFromConfig
    I->>V: 创建 CodeObject / Frame 并进入执行
    V-->>U: 正常输出或异常
```

补充说明：

- `Modules/getpath.py` 是冻结执行的路径计算规范，不只是辅助脚本。
- `Modules/main.c` 是理解启动路径最重要的 C 文件。
- 入口程序 `Programs/python.c` 极薄，说明设计上尽量把主逻辑留在可复用库层。

### 5.2 场景二：导入模块

```mermaid
sequenceDiagram
    autonumber
    participant VM as 执行器
    participant IMP as import.c
    participant BOOT as _frozen_importlib
    participant SYS as sys.modules
    participant MOD as 模块对象/扩展模块

    VM->>IMP: IMPORT_NAME
    IMP->>SYS: 查询缓存
    alt 已导入
        SYS-->>VM: 返回现有模块
    else 未导入
        IMP->>BOOT: 调用 bootstrap finder/loader
        BOOT->>MOD: 创建并执行模块
        MOD->>SYS: 注册到 sys.modules
        SYS-->>VM: 返回模块对象
    end
```

### 5.3 场景三：生成器与协程恢复

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Suspended: RETURN_GENERATOR
    Suspended --> Running: send()/__next__()
    Running --> Suspended: YIELD_VALUE
    Running --> Completed: RETURN_VALUE / StopIteration
    Suspended --> Closed: close()/dealloc
    Completed --> [*]
    Closed --> [*]
```

这张图对应 `InternalDocs/generators.md` 的核心事实：生成器不是“普通函数 + 标志位”，而是带嵌入式 `_PyInterpreterFrame` 的专门对象。

### 5.4 场景四：异常展开

```mermaid
flowchart TD
    A["opcode 执行抛出异常"] --> B["查询 co_exceptiontable"]
    B --> C{"当前 code object 有 handler?"}
    C -- 有 --> D["按 handler stack depth 修栈"]
    D --> E["必要时压入 lasti"]
    E --> F["跳转到 handler 继续执行"]
    C -- 没有 --> G["回退到调用者 frame"]
    G --> H{"还有调用者?"}
    H -- 有 --> B
    H -- 没有 --> I["构造 traceback 并返回 NULL"]
```

### 5.5 场景五：热点优化

```mermaid
sequenceDiagram
    autonumber
    participant T1 as Tier 1 Adaptive Interpreter
    participant IP as Inline Cache / Backoff
    participant OPT as optimizer.c
    participant EX as Executor
    participant T2 as Tier 2 / jit.c

    T1->>IP: 执行循环并累积热点
    IP-->>T1: 达阈值
    T1->>OPT: _PyOptimizer_Optimize(frame, instr)
    OPT->>EX: 构造 superblock executor
    EX->>T2: 解释执行 uop 或编译机器码
    T2-->>T1: 回到下一条 Tier 1 指令
```

### 5.6 并发与隔离

CPython 3.14.3 的并发架构不能只用“有 GIL”一句话概括：

- 传统构建依然以 GIL 保护大部分 Python 对象访问。
- `Py_NewInterpreterFromConfig` 支持每解释器 GIL 的隔离模型。
- `--disable-gil` 构建引入自由线程变体，并要求扩展显式声明 GIL 能力。
- 自由线程下，容器 API、borrowed reference、对象分配域和 GC 元数据规则都发生变化。

这意味着运行视图中存在两条并发路线：

- 隔离优先：多个解释器，各自持有独立 GIL。
- 共享优先：自由线程构建下，提升对象级线程安全要求。

## 6. 部署视图：同一个内核如何落到不同平台

### 6.1 交付对象

| 交付对象 | 说明 |
| --- | --- |
| `python` / `python.exe` | 命令行入口 |
| `libpython` / DLL / Framework | 核心运行时库 |
| `Lib/` | 纯 Python 标准库 |
| `lib-dynload` / `.pyd/.so` | 原生扩展模块 |
| 平台包 | Android 包、iOS XCFramework、WASM 构建目录等 |

### 6.2 平台部署差异

| 平台 | 主要关注点 |
| --- | --- |
| Unix | `configure` 选项、`pybuilddir.txt`、安装前缀、`lib-dynload` |
| Windows | 解决方案分项目、外部依赖获取、`.pyd`/DLL 布局 |
| WASM | 线程、网络、动态扩展受限，标准库挂载方式特殊 |
| Android | build/host 双阶段构建，testbed 与打包链配套 |
| iOS | framework 强约束、XCFramework 聚合、多架构构建 |
| 嵌入式 | `PyConfig`、宿主路径与初始化策略、模块供应方式 |

### 6.3 一个部署图

```mermaid
flowchart LR
    SRC["CPython 源码树"] --> GEN["生成 parser/opcode/frozen 产物"]
    GEN --> B1["Unix 构建"]
    GEN --> B2["Windows 构建"]
    GEN --> B3["WASM 构建"]
    GEN --> B4["Android 构建"]
    GEN --> B5["iOS 构建"]

    B1 --> T1["python + libpython + Lib"]
    B2 --> T2["python.exe + DLL + pyd"]
    B3 --> T3["wasm runtime + stdlib bundle"]
    B4 --> T4["Android host/prefix/package"]
    B5 --> T5["Python.xcframework"]
```

## 7. 设计评估与维护建议

### 7.1 这套架构的长处

- 前端、编译、执行、对象系统分层清楚，便于演进。
- 生成链把语法、opcode、frozen bootstrap 的事实源集中化。
- `InternalDocs/` 与 `Doc/` 形成较好的“源码 + 文档”双证据体系。
- 多平台构建虽然复杂，但边界清晰，各平台有自己的脚手架入口。

### 7.2 主要复杂度来源

- 解释器核心与生成代码高度耦合，新人容易只改产物不改事实源。
- 自由线程、多解释器隔离、JIT 三条演进线会在未来继续交织。
- 导入系统涉及冻结模块、自举、模块缓存、扩展初始化，多层叠加。
- 平台差异较大，路径、动态装载、framework、交叉编译策略并不统一。

### 7.3 面向维护者的建议阅读路径

| 目标 | 推荐阅读 |
| --- | --- |
| 改语法 | `Grammar/python.gram` -> `InternalDocs/parser.md` -> `Parser/` -> `InternalDocs/compiler.md` |
| 改字节码/执行 | `Python/bytecodes.c` -> `Tools/cases_generator` -> `InternalDocs/interpreter.md` -> `ceval.c` |
| 改 JIT/Tier 2 | `InternalDocs/jit.md` -> `Python/tier2_engine.md` -> `optimizer.c` -> `jit.c` |
| 改对象/GC | `Objects/object_layout.md` -> `InternalDocs/garbage_collector.md` -> `Objects/` + `Python/gc*.c` |
| 改启动/嵌入 | `Programs/python.c` -> `Modules/main.c` -> `Modules/getpath.py` -> `Doc/extending/embedding.rst` |
| 改并发 | `Doc/c-api/init.rst` -> `Doc/howto/free-threading-extensions.rst` -> `pycore_runtime_structs.h` |

## 8. 结语

如果说方案 A 强调“CPython 作为一个平台系统应该怎样被审视”，那么本方案强调的是“CPython 作为一个源码工程应该怎样被真正读懂”。两种写法讨论的是同一个系统，但本方案更适合作为研发团队内部的架构入门手册、源码阅读导图和后续修改的工作底图。
