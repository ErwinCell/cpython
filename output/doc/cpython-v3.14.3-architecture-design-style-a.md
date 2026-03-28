# CPython v3.14.3 架构设计说明书
## 方案 A：企业架构评审版

## 文档控制

- 系统名称：CPython
- 基线版本：`v3.14.3`
- 基线提交：`323c59a5e348347be2ce2b7ea55fcb30bf68b2d3`
- 文档定位：面向架构评审、技术治理、跨团队沟通的正式架构说明书
- 主要证据源：`design.pdf` 的 4+1 视图章节、`README.rst`、`InternalDocs/*`、`Doc/*`、`Makefile.pre.in`、`configure`、`PCbuild/readme.txt`、`Tools/wasm/README.md`、`Android/README.md`、`Apple/iOS/README.md`

## 执行摘要

CPython 是 Python 语言的参考实现与工业级运行时平台。它不是单一解释器循环那么简单，而是由语言前端、编译器、字节码执行引擎、对象与内存管理、模块与扩展机制、跨平台构建发布系统共同构成的复合型软件系统。

针对 `design.pdf` 中的 4+1 方法，本文将 CPython 映射为：

- 用例视图：以脚本执行、模块导入、嵌入集成、扩展开发、平台构建为架构驱动用例。
- 逻辑视图：以解析、编译、代码对象、帧、解释器、对象模型、导入系统、运行时状态为核心逻辑结构。
- 开发视图：以 `Parser/`、`Python/`、`Objects/`、`Modules/`、`Lib/`、`Include/`、`Tools/`、`Doc/` 等目录和生成链为核心代码模型。
- 部署视图：以源码发布、Unix 构建、Windows 解决方案、WASM、Android、iOS、嵌入式分发为核心交付与部署模型。
- 运行视图：以启动、路径初始化、解析编译执行、导入自举、热路径优化、异常展开、生成器恢复、GC 与并发控制为核心运行行为。

CPython 3.14.3 的关键架构特征包括：PEG 解析器、AST 到 CFG 再到字节码的编译链、轻量级 `_PyInterpreterFrame` 帧模型、自适应解释器与可选 Tier 2/JIT、引用计数为主并辅以循环 GC、冻结 importlib 自举、以及面向自由线程与多解释器隔离的演进能力。

## 1. 4+1 方法与本项目映射

### 1.1 从 `design.pdf` 提炼的 4+1 要点

根据 `design.pdf` 第 3 章，4+1 视图的核心思想是：用例视图作为“+1”驱动四个主视图，逻辑、开发、部署、运行分别从不同侧面描述同一个系统，并通过用例串接与校验一致性。

本项目对应关系如下：

| `design.pdf` 术语 | 本文映射到 CPython 的含义 |
| --- | --- |
| 用例视图 | 谁使用 CPython、为什么使用、哪些场景真正驱动架构 |
| 逻辑视图 | 解释器前端、编译器、代码对象、帧、对象系统、导入系统、运行时状态之间的职责与关系 |
| 开发视图 | 源码目录、生成代码、构建工程、平台脚本、测试与文档体系 |
| 部署视图 | 不同平台上的构建、交付、安装、嵌入与运行形态 |
| 运行视图 | 从 `python script.py` 到执行热路径、异常处理、生成器恢复、GC 的动态行为 |

### 1.2 4+1 在本文中的章节落位

| 4+1 视图 | 本文章节 | 产出形式 |
| --- | --- | --- |
| 用例视图 | 第 2 章 | 上下文模型、用例模型、架构驱动场景 |
| 逻辑视图 | 第 3 章 | C4 容器/组件图、数据模型、领域与技术模型 |
| 开发视图 | 第 4 章 | 代码模型、生成链、构建模型 |
| 部署视图 | 第 5 章 | 交付模型、平台部署模型 |
| 运行视图 | 第 6 章 | 启动、导入、执行、优化、异常与并发时序/活动模型 |

### 1.3 采用 4+1 的收益

- 对外沟通时，不把 CPython 简化成“一个 C 写的解释器”，而是呈现其作为语言平台的完整形态。
- 对内分析时，能把目录结构、运行机制、平台构建、质量属性统一进同一套框架。
- 对演进评审时，能显式讨论自由线程、JIT、多解释器隔离等变化对不同视图的影响。

## 2. 用例视图

### 2.1 干系人与上下文模型

```mermaid
C4Context
    title CPython System Context

    Person(pyuser, "Python 应用开发者", "运行脚本、模块和应用")
    Person(extdev, "扩展模块开发者", "基于 C API / Stable ABI 扩展 CPython")
    Person(embedder, "宿主系统开发者", "把 CPython 嵌入 C/C++/平台应用")
    Person(coredev, "CPython 核心开发者", "演进解释器、运行时和工具链")

    System(cpython, "CPython", "Python 语言参考实现与跨平台运行时")

    System_Ext(os, "操作系统与文件系统", "提供进程、线程、文件、动态装载、网络等基础能力")
    System_Ext(toolchain, "C/C++ 与平台工具链", "configure, make, MSVC, Clang, Xcode, Android SDK, Emscripten")
    System_Ext(extpkg, "第三方扩展与生态", "C 扩展、嵌入宿主、打包分发、平台集成")

    Rel(pyuser, cpython, "执行 Python 程序、导入模块、调试与测试")
    Rel(extdev, cpython, "调用 C API / 构建扩展 / 对接多解释器与自由线程")
    Rel(embedder, cpython, "初始化解释器、执行代码、嵌入运行时")
    Rel(coredev, cpython, "修改语法、字节码、运行时、构建系统")

    Rel(cpython, os, "运行于", "POSIX / Windows / WASM / Mobile")
    Rel(cpython, toolchain, "构建依赖", "configure/make, PCbuild, Apple, Android, Tools/wasm")
    Rel(cpython, extpkg, "提供接口与运行环境", "Python C API, Stable ABI, import/embedding")
```

### 2.2 架构驱动用例

| 用例编号 | 用例名称 | 主要参与者 | 对架构的驱动点 |
| --- | --- | --- | --- |
| UC-01 | 执行脚本或模块 | Python 应用开发者 | 启动链、路径计算、导入、自举、编译与执行 |
| UC-02 | 导入标准库与扩展模块 | Python 应用开发者、扩展开发者 | 冻结 importlib、自举导入、`sys.modules`、动态装载、扩展初始化 |
| UC-03 | 解释执行热循环 | Python 应用开发者、核心开发者 | 自适应解释器、inline cache、Tier 2 executor、实验性 JIT |
| UC-04 | 嵌入 CPython | 宿主系统开发者 | `PyConfig`、初始化 API、路径配置、运行边界 |
| UC-05 | 构建并发布多平台版本 | 核心开发者、平台工程师 | Unix/Windows/WASM/Android/iOS 多套构建与交付模型 |
| UC-06 | 在并发场景下安全运行 | 核心开发者、扩展开发者 | GIL、多解释器隔离、自由线程、GC 与线程状态管理 |

### 2.3 用例模型

```mermaid
flowchart LR
    user["Python 应用开发者"] --> u1["执行脚本 / 模块"]
    user --> u2["导入标准库与扩展"]
    user --> u3["运行 REPL / 测试 / 调试"]

    ext["扩展模块开发者"] --> u2
    ext --> u4["构建 C 扩展并声明 GIL 能力"]

    emb["宿主系统开发者"] --> u5["嵌入解释器并执行代码"]

    core["核心开发者"] --> u6["修改语法与编译链"]
    core --> u7["优化解释器 / JIT / GC / 并发"]
    core --> u8["维护多平台构建与发布"]
```

### 2.4 用例视图结论

- CPython 的首要目标不是“把 Python 代码翻译成字节码”这么单一，而是向多类干系人提供一套可执行、可嵌入、可扩展、可移植、可演进的运行时平台。
- 用例视图直接决定了后续四视图必须同时覆盖：语言执行链、源码组织、平台交付、运行行为。
- `design.pdf` 提到“用例视图不增加设计元素，只驱动和验证其余四视图”，这一点非常适合 CPython：所有后续结构都能回收到脚本执行、导入、嵌入、构建、并发等场景。

## 3. 逻辑视图

### 3.1 总体逻辑分解

```mermaid
C4Container
    title CPython Logical Container View

    Person(user, "用户/开发者")
    System_Ext(os, "操作系统")
    System_Ext(toolchain, "构建工具链")

    Container_Boundary(cpy, "CPython 工程") {
        Container(cli, "命令行与嵌入入口", "Programs/python.c, Modules/main.c", "接收参数、初始化运行时、进入脚本/模块执行")
        Container(core, "核心运行时", "Python/, Objects/, Include/", "解释执行、对象模型、线程状态、GC、优化器")
        Container(frontend, "语言前端与编译器", "Parser/, Python/compile.c", "词法分析、PEG 解析、AST、符号表、CFG、字节码")
        Container(imports, "导入与模块子系统", "Python/import.c, Lib/importlib", "冻结自举、sys.modules、内建与扩展导入")
        Container(stdlib, "标准库", "Lib/", "Python 语言层能力与运行时支撑")
        Container(extmods, "内建/扩展模块层", "Modules/", "C 扩展、平台绑定、性能敏感模块")
        Container(buildsys, "构建与代码生成系统", "configure, Makefile.pre.in, Tools/", "生成 parser/opcode/importlib 冻结文件并完成多平台构建")
    }

    Rel(user, cli, "运行/嵌入")
    Rel(cli, frontend, "触发编译")
    Rel(cli, core, "初始化并进入执行")
    Rel(core, imports, "委托导入")
    Rel(imports, stdlib, "加载 Python 模块")
    Rel(imports, extmods, "加载内建与扩展模块")
    Rel(core, stdlib, "执行标准库代码")
    Rel(buildsys, frontend, "生成 parser.c / AST 代码")
    Rel(buildsys, core, "生成 opcode metadata / executor cases / frozen modules")
    Rel(core, os, "调用线程、文件、动态库、时钟、信号等能力")
    Rel(buildsys, toolchain, "使用编译器/链接器/平台 SDK")
```

### 3.2 核心组件模型

```mermaid
C4Component
    title CPython Core Runtime Component View

    Container(cli, "CLI/Embedding Entry", "Programs/python.c, Modules/main.c")
    ContainerDb(codeobj, "Code Objects", "PyCodeObject")
    ContainerDb(state, "Runtime State", "PyRuntimeState / PyInterpreterState / PyThreadState")

    Container_Boundary(runtime, "Core Runtime") {
        Component(parser, "Parser Front-End", "Parser/", "Tokenizer + PEG parser + AST 构建")
        Component(compiler, "Compiler Pipeline", "Python/compile.c + flowgraph.c + assemble.c", "AST -> 符号表 -> CFG -> 字节码")
        Component(eval, "Adaptive Eval Loop", "Python/ceval.c", "Tier 1 字节码解释与调度")
        Component(optimizer, "Optimizer / Tier 2 / JIT", "Python/optimizer.c + jit.c", "热路径 executor 与实验性 JIT")
        Component(objects, "Object & Memory Runtime", "Objects/ + obmalloc + gc", "对象、类型、引用计数、循环 GC")
        Component(importsys, "Import Bootstrap", "Python/import.c + Lib/importlib", "冻结 importlib、自举与模块注册")
    }

    Rel(cli, parser, "源码/命令触发")
    Rel(parser, compiler, "产生 AST")
    Rel(compiler, codeobj, "生成")
    Rel(codeobj, eval, "被执行")
    Rel(eval, optimizer, "热点触发优化")
    Rel(eval, objects, "操作对象与引用")
    Rel(eval, importsys, "IMPORT_NAME / import hooks")
    Rel(importsys, objects, "创建模块对象")
    Rel(eval, state, "读取/更新线程与解释器状态")
    Rel(optimizer, state, "访问优化器与 executor 状态")
```

### 3.3 数据模型

```mermaid
classDiagram
    class PyObject {
        +ob_refcnt
        +ob_type
    }

    class PyTypeObject {
        +tp_name
        +tp_flags
        +tp_methods
    }

    class PyCodeObject {
        +co_code_adaptive
        +co_exceptiontable
        +co_linetable
        +co_executors
    }

    class InterpreterFrame {
        +_PyInterpreterFrame
        +localsplus
        +instr_ptr
        +return_offset
        +previous
    }

    class PyThreadState {
        +current_frame
        +exc_info
        +py_recursion_remaining
    }

    class PyInterpreterState {
        +imports
        +ceval
        +optimizer
        +runtime
    }

    class PyRuntimeState {
        +interpreters
        +allocators
        +imports
        +ceval
    }

    class PyGenObject {
        +embedded frame
        +execution state
    }

    PyObject <|-- PyTypeObject
    PyObject <|-- PyCodeObject
    PyObject <|-- PyGenObject
    PyCodeObject --> InterpreterFrame : executed by
    InterpreterFrame --> PyThreadState : current_frame
    PyThreadState --> PyInterpreterState : belongs to
    PyInterpreterState --> PyRuntimeState : points to
    PyGenObject *-- InterpreterFrame : embeds
```

关键解释：

- `PyObject` 与 `PyTypeObject` 构成一切 Python 对象的基础对象模型。
- `PyCodeObject` 是编译产物核心，保存字节码、异常表、源码位置表以及可选 executor。
- `_PyInterpreterFrame` 是 3.11 以后轻量级帧模型的核心，承载 locals、eval stack 和指令指针。
- `PyThreadState`、`PyInterpreterState`、`PyRuntimeState` 构成线程级、解释器级、进程级的运行时状态层级。
- `PyGenObject` 把 `_PyInterpreterFrame` 嵌入生成器对象中，避免单独堆分配。

### 3.4 领域模型

从领域边界看，CPython 可以分成五个主域：

| 领域 | 核心职责 | 代表目录/文件 |
| --- | --- | --- |
| 语言前端域 | 词法、语法、AST、错误恢复 | `Parser/`, `Grammar/`, `InternalDocs/parser.md` |
| 编译执行域 | 符号表、伪指令、CFG、字节码、解释执行、优化 | `Python/compile.c`, `Python/flowgraph.c`, `Python/assemble.c`, `Python/ceval.c` |
| 对象运行时域 | 对象头、类型系统、引用计数、GC、内存分配 | `Objects/`, `Include/internal/pycore_gc.h`, `InternalDocs/garbage_collector.md` |
| 模块互操作域 | import、自举、冻结模块、内建/扩展模块、嵌入 API | `Python/import.c`, `Lib/importlib`, `Modules/`, `Doc/extending/embedding.rst` |
| 平台与工程域 | 构建、代码生成、跨平台交付、文档与测试 | `configure`, `Makefile.pre.in`, `Tools/`, `PCbuild/`, `Apple/`, `Android/` |

### 3.5 功能模型

CPython 在产品能力层面可分解为：

- 语言解析与编译：把源码转换成 `PyCodeObject`。
- 解释执行与优化：执行字节码，维护 frame/stack，按热点进行 specialization 和 executor 优化。
- 对象与类型系统：提供内建对象、类型分派、描述符、函数对象、异常对象等统一运行时语义。
- 模块与导入系统：实现 `sys.modules`、查找器/加载器、自举 importlib、扩展模块注册与导入。
- 并发与隔离：提供线程状态、GIL、多解释器、自由线程构建变体。
- 平台适配与发布：支持 Unix、Windows、WASM、Android、iOS 和嵌入式宿主。

### 3.6 技术模型

| 技术面 | 选型/机制 | 架构意义 |
| --- | --- | --- |
| 主实现语言 | C | 保持可移植性、低层控制力与 ABI 稳定性 |
| 语法解析 | PEG | 支持更灵活语法演进与动作驱动 AST 构建 |
| 编译中间表示 | AST + CFG + pseudo instructions | 便于优化、异常表构建与代码生成 |
| 执行模型 | 栈式字节码虚拟机 | 指令紧凑、实现成熟、便于 specialization |
| 热点优化 | 自适应解释器 + Tier 2 executor + 实验性 JIT | 兼顾稳定性与性能演进 |
| 内存管理 | 引用计数 + 循环 GC | 明确对象生命周期并处理环引用 |
| 导入自举 | 冻结 `importlib._bootstrap` / `_bootstrap_external` | 避免启动期导入悖论 |
| 可扩展性 | C API、Stable ABI、嵌入 API | 兼容扩展生态与宿主集成 |
| 并发演进 | 每解释器 GIL、可选 `--disable-gil` | 为多核与隔离并发提供路线 |

## 4. 开发视图

### 4.1 代码模型

根据 `v3.14.3` 基线文件统计，主要顶层目录规模如下：

| 目录 | 文件数 | 主要职责 |
| --- | ---: | --- |
| `Lib/` | 2405 | 标准库 Python 代码 |
| `Doc/` | 621 | 官方文档与 C API 文档 |
| `Modules/` | 605 | C 扩展、内建模块、启动相关模块 |
| `Tools/` | 414 | 生成脚本、构建工具、辅助工具链 |
| `Include/` | 284 | C API 与内部头文件 |
| `Objects/` | 138 | 内建对象实现 |
| `Python/` | 130 | 解释器、编译器、运行时核心 |
| `Parser/` | 26 | PEG 解析器和相关辅助 |
| `InternalDocs/` | 18 | 维护者视角的内部设计文档 |
| `Programs/` | 9 | 可执行入口与冻结工具 |

这说明 CPython 的开发视图不是“核心解释器 + 少量外围代码”，而是“核心运行时 + 大量平台、文档、工具、标准库与生成链”的工程体系。

### 4.2 构建模型

```mermaid
flowchart TD
    G["Grammar/python.gram"] --> PG["Tools/peg_generator"]
    PG --> P["Parser/parser.c"]

    A["Parser/Python.asdl"] --> AC["Parser/asdl_c.py"]
    AC --> ASTC["Python/Python-ast.c"]
    AC --> ASTH["Include/internal/pycore_ast.h"]

    B["Python/bytecodes.c"] --> CG["Tools/cases_generator"]
    CG --> GC["Python/generated_cases.c.h"]
    CG --> EC["Python/executor_cases.c.h"]
    CG --> OM["Include/internal/pycore_opcode_metadata.h"]

    I["Lib/importlib/_bootstrap*.py"] --> FM["Programs/_freeze_module / frozen modules"]

    CFG["configure + Makefile.pre.in / PCbuild / Apple / Android / Tools/wasm"] --> BUILD["平台构建产物"]

    P --> BUILD
    ASTC --> BUILD
    GC --> BUILD
    EC --> BUILD
    OM --> BUILD
    FM --> BUILD
```

构建模型的关键点：

- 语法、AST、opcode、frozen importlib 都不是纯手写成品，而是“源码 + 生成脚本 + 生成结果”三位一体。
- `Tools/cases_generator` 使 `Python/bytecodes.c` 成为解释器与 Tier 2 生成链的单一事实源。
- `Programs/_freeze_module` 和 frozen module 机制保障启动期无需依赖完整 importlib 源码导入即可自举。
- 平台构建不是单轨模型：Unix 依赖 `configure`/`make`，Windows 依赖 `PCbuild`，移动与 WASM 依赖专门脚本。

### 4.3 代码与构建耦合关系

| 逻辑对象 | 开发视图对应物 | 说明 |
| --- | --- | --- |
| 语言前端 | `Grammar/`, `Parser/`, `Python/ast*.c` | 语法定义与 parser 生成强耦合 |
| 编译器 | `Python/compile.c`, `flowgraph.c`, `assemble.c`, `symtable.c` | 从 AST 到字节码的核心实现 |
| 执行引擎 | `Python/ceval.c`, `specialize.c`, `optimizer.c`, `jit.c` | Tier 1 到 Tier 2/JIT 的实现 |
| 对象与内存 | `Objects/`, `Python/gc*.c`, `Include/internal/pycore_*.h` | 对象/GC/allocator |
| 导入系统 | `Python/import.c`, `Lib/importlib`, frozen modules | 启动期与运行期导入协同 |
| 模块层 | `Modules/` | 内建模块、扩展模块、平台绑定 |

## 5. 部署视图

### 5.1 交付模型

CPython 的交付不是一个单一二进制，而是一个交付集合：

- 入口程序：`python` / `python.exe` / 嵌入式宿主入口。
- 核心运行时：`libpython` 或平台等价运行库。
- 标准库：`Lib/` 下的纯 Python 模块与脚本。
- 原生扩展模块：`lib-dynload` 或 `.pyd/.so` 扩展。
- 构建与生成辅助：冻结模块、生成头文件、平台配置数据。
- 文档与测试：`Doc/`、`Lib/test/`、平台 testbed。

### 5.2 部署模型

```mermaid
flowchart LR
    subgraph BuildHost["构建主机"]
        SRC["CPython 源码"]
        TOOL["平台工具链"]
        BUILD["构建过程"]
    end

    subgraph Artifact["交付产物"]
        EXE["python / python.exe"]
        LIB["libpython / Python.framework / DLL"]
        STDLIB["Lib/ + lib-dynload"]
    end

    subgraph Targets["部署目标"]
        UNIX["Unix/Linux/macOS"]
        WIN["Windows"]
        WASM["WASI / Emscripten"]
        ANDR["Android"]
        IOS["iOS XCFramework"]
        EMB["嵌入式宿主应用"]
    end

    SRC --> BUILD
    TOOL --> BUILD
    BUILD --> EXE
    BUILD --> LIB
    BUILD --> STDLIB

    EXE --> UNIX
    EXE --> WIN
    LIB --> EMB
    LIB --> IOS
    EXE --> WASM
    EXE --> ANDR
    STDLIB --> UNIX
    STDLIB --> WIN
    STDLIB --> WASM
    STDLIB --> ANDR
    STDLIB --> IOS
```

### 5.3 平台部署剖面

| 平台 | 主要入口 | 部署特征 |
| --- | --- | --- |
| Unix/Linux/macOS | `./configure && make && make install` | 典型源码构建，支持 `--enable-optimizations`、`--with-lto` |
| Windows | `PCbuild/build.bat`, `pcbuild.sln` | 解决方案分项目构建，支持 Release/Debug/PGO，产出 `.exe/.dll/.pyd` |
| WASM | `Tools/wasm/wasm_build.py` | 支持 `wasm32-emscripten` 与 `wasm32-wasi`，受线程/网络/动态扩展限制 |
| Android | `Android/android.py` | 先构建 build Python，再构建 host Python，支持打包和 testbed |
| iOS | `python Apple build iOS` | 强制 framework 形态，交付 `Python.xcframework` |
| 嵌入式宿主 | `PyConfig` / `Py_InitializeFromConfig` | 由宿主应用控制生命周期和路径策略 |

### 5.4 部署视图结论

- CPython 的部署视图高度平台化，但共享同一逻辑内核。
- iOS、Android、WASM 不是“附带脚本”，而是体系化的交付分支。
- 多平台支持反向影响开发视图与逻辑视图，例如路径计算、冻结模块、交叉构建、平台包装器都必须成为一等设计元素。

## 6. 运行视图

### 6.1 启动与脚本执行时序

```mermaid
sequenceDiagram
    autonumber
    actor User as 用户
    participant Entry as Programs/python.c
    participant Main as Modules/main.c
    participant Runtime as PyRuntimeState
    participant Init as Py_InitializeFromConfig
    participant Import as Frozen importlib
    participant Exec as _PyEval_EvalFrameDefault

    User->>Entry: python script.py
    Entry->>Main: Py_BytesMain / Py_Main
    Main->>Runtime: _PyRuntime_Initialize()
    Main->>Main: _Py_PreInitializeFromPyArgv()
    Main->>Init: PyConfig_SetArgv + Py_InitializeFromConfig()
    Init->>Import: 初始化导入系统并自举 importlib
    Main->>Exec: 运行命令 / 文件 / 模块
    Exec-->>User: 输出结果或异常
```

关键说明：

- `Programs/python.c` 只是最薄入口，真正主流程在 `Modules/main.c`。
- 启动过程显式分为运行时初始化、预初始化、配置收集、完整初始化、执行阶段。
- `Modules/getpath.py` 作为冻结字节码参与路径计算，是启动行为的重要组成部分。

### 6.2 编译与执行活动模型

```mermaid
flowchart TD
    S["源码/命令输入"] --> T["Tokenizer"]
    T --> P["PEG Parser"]
    P --> A["AST"]
    A --> ST["Symbol Table"]
    ST --> PI["Pseudo Instructions"]
    PI --> CFG["Control Flow Graph"]
    CFG --> BC["Bytecode + Exception Table + Location Table"]
    BC --> CO["PyCodeObject"]
    CO --> F["_PyInterpreterFrame"]
    F --> E["Tier 1 Eval Loop"]
    E --> H{"热路径?"}
    H -- 否 --> R["继续解释执行"]
    H -- 是 --> O["_PyOptimizer_Optimize"]
    O --> X["Executor / Tier 2 / JIT"]
    X --> R
```

### 6.3 导入自举时序

```mermaid
sequenceDiagram
    autonumber
    participant Main as 初始化流程
    participant Imp as Python/import.c
    participant Frozen as _frozen_importlib
    participant Sys as sys.modules
    participant Std as Lib/importlib
    participant Ext as 内建/扩展模块

    Main->>Imp: 初始化 import 状态
    Imp->>Frozen: 加载冻结 importlib bootstrap
    Frozen->>Sys: 建立 sys.modules / meta_path 基础
    Frozen->>Std: 接管 importlib 逻辑
    Std->>Ext: 查找并加载内建或扩展模块
    Ext-->>Sys: 注册模块对象
```

### 6.4 热点优化与 Tier 2/JIT 时序

```mermaid
sequenceDiagram
    autonumber
    participant Frame as 当前 Frame
    participant Eval as Tier 1 Eval Loop
    participant Cache as Inline Cache
    participant Opt as _PyOptimizer_Optimize
    participant Exec as Executor
    participant JIT as jit.c / tier2

    Frame->>Eval: 执行字节码
    Eval->>Cache: 更新 JUMP_BACKWARD 热点计数
    Cache-->>Eval: 达到阈值
    Eval->>Opt: 构造优化 trace
    Opt->>Exec: 生成 executor
    Exec->>JIT: 解释执行 uop 或编译为机器码
    JIT-->>Eval: 返回下一条 Tier 1 指令位置
```

### 6.5 关键运行机制

| 主题 | 机制 | 设计含义 |
| --- | --- | --- |
| 帧模型 | `_PyInterpreterFrame` + 按线程连续栈 | 降低调用开销，提高局部性 |
| 生成器 | `PyGenObject` 内嵌 frame | 恢复成本低，适配 `yield/send` |
| 异常处理 | 零成本异常表 | 常规路径不付出 `try` 运行时开销 |
| 导入 | 冻结 `importlib` + `sys.modules` + import lock | 解决自举和并发导入一致性 |
| GC | 引用计数 + 循环 GC | 兼顾及时回收与环检测 |
| 并发 | GIL / 每解释器 GIL / `--disable-gil` 变体 | 在兼容性与多核之间逐步演进 |
| 多解释器 | `Py_NewInterpreterFromConfig` | 提供隔离并发而非共享状态并发 |

### 6.6 运行视图结论

- CPython 运行视图的核心不是单循环，而是“帧 + 代码对象 + 线程状态 + 解释器状态 + 导入系统 + 对象系统”的联动。
- 3.14.3 已体现明显的双层性能架构：稳定的 Tier 1 自适应解释器，加上实验性的 Tier 2/JIT 演进链。
- 自由线程与每解释器 GIL 让运行视图不再只讨论“是否持有全局锁”，而是开始区分解释器隔离与对象级线程安全策略。

## 7. 质量属性与架构决策

### 7.1 关键质量属性

| 质量属性 | 架构手段 |
| --- | --- |
| 可移植性 | 分层运行时、平台专用构建脚本、受控的 OS 抽象与路径初始化 |
| 性能 | 轻量帧、adaptive bytecode、inline cache、Tier 2 executor、可选 JIT、PGO/LTO |
| 可扩展性 | C API、Stable ABI、嵌入 API、模块导入机制 |
| 可维护性 | `InternalDocs/`、`Doc/`、代码生成单一事实源、目录分层 |
| 可观测性 | 位置表、异常表、frame 对象、调试偏移、测试体系 |
| 并发可演进性 | 每解释器 GIL、自由线程构建、GC 双实现 |

### 7.2 关键架构决策

- 采用 PEG 解析器而非 LL(1)，优先语法可演进性与表达能力。
- 保持栈式字节码 VM 作为稳定核心，在其上叠加 specialization 和 executor，而非直接改成全编译型架构。
- 保持 C API 与 Stable ABI 生态兼容，使 CPython 既是运行时也是平台。
- 用冻结 importlib 自举，避免启动阶段循环依赖。
- 在并发方面并行推进“每解释器隔离”和“自由线程”两条路线，而不是单点替换。

## 8. 风险与演进关注点

- 生成代码链条较长，任何语法、opcode、冻结模块修改都可能跨越多个目录与脚本。
- 自由线程仍是演进中能力，扩展生态兼容性是系统级风险。
- `--disable-gil` 与实验性 JIT 在当前基线上存在配置互斥，说明并发与性能路线尚未完全收敛。
- 多平台部署虽然成熟，但路径初始化、动态库布局、框架封装、WASM 限制差异较大，增加发布复杂度。
- 多解释器隔离可提供真正多核并行，但对象共享与扩展兼容会引入新的架构纪律要求。

## 9. 证据索引

### 9.1 4+1 方法来源

- `design.pdf` 第 3 章：4+1 视图、上下文模型、用例模型、逻辑模型、代码模型、构建模型、交付模型、部署模型、运行模型。

### 9.2 关键仓库文档

- `README.rst`
- `InternalDocs/parser.md`
- `InternalDocs/compiler.md`
- `InternalDocs/interpreter.md`
- `InternalDocs/jit.md`
- `InternalDocs/frames.md`
- `InternalDocs/code_objects.md`
- `InternalDocs/garbage_collector.md`
- `InternalDocs/exception_handling.md`
- `InternalDocs/generators.md`
- `Objects/object_layout.md`
- `Python/vm-state.md`
- `Python/tier2_engine.md`
- `Doc/extending/embedding.rst`
- `Doc/c-api/init.rst`
- `Doc/howto/free-threading-extensions.rst`
- `Doc/faq/library.rst`
- `PCbuild/readme.txt`
- `Tools/wasm/README.md`
- `Android/README.md`
- `Apple/iOS/README.md`

### 9.3 关键源码入口

- `Programs/python.c`
- `Modules/main.c`
- `Modules/getpath.py`
- `Python/import.c`
- `Python/compile.c`
- `Python/flowgraph.c`
- `Python/assemble.c`
- `Python/ceval.c`
- `Python/optimizer.c`
- `Python/jit.c`
- `Python/gc.c`
- `Objects/*.c`
- `Include/internal/pycore_runtime_structs.h`

## 结论

从 4+1 方法看，CPython 3.14.3 已经不是“单一解释器实现”，而是兼具语言前端、编译器、执行引擎、对象运行时、扩展平台和多平台交付体系的软件平台。其最显著的架构价值在于：用稳定的 C 核心承载高度演进中的语言能力、性能能力与并发能力，同时保持生态兼容与平台可移植性。
