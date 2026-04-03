# CPython 构建模型 (Build Model)

本文档描述 CPython 项目在 4+1 视图中开发视图的**构建模型**，包括构建流程、构建工具、构建产物及依赖关系。

---

## 1. 构建模型概述

构建模型描述了从源代码到可执行产物的转换过程，包括：

- 构建工具链
- 构建流程与步骤
- 构建配置管理
- 依赖管理
- 构建产物

---

## 2. 构建流程总览

### 2.1 双平台构建流程

```mermaid
graph TB
    subgraph "源代码准备"
        SRC[源代码 checkout]
        EXT_SRC[外部依赖源码]
    end

    subgraph "平台选择"
        PLATFORM{目标平台}
    end

    subgraph "Unix/Linux/macOS 构建"
        direction TB
        AUTOCONF[autoconf<br/>生成configure]
        CONFIGURE[./configure<br/>配置检测]
        MAKEFILE[生成Makefile]
        MAKE[make<br/>编译链接]
        MAKE_TEST[make test<br/>运行测试]
        MAKE_INSTALL[make install<br/>安装]
    end

    subgraph "Windows 构建"
        direction TB
        GET_EXT[get_externals.bat<br/>获取外部依赖]
        BUILD_BAT[build.bat<br/>启动构建]
        MSBUILD[MSBuild<br/>编译链接]
        RT_TEST[rt.bat<br/>运行测试]
        MSI[生成安装包<br/>Tools/msi]
    end

    subgraph "构建产物"
        UNIX_OUT[python可执行文件<br/>libpython.so/dylib]
        WIN_OUT[python.exe<br/>python3.dll]
    end

    SRC --> PLATFORM
    EXT_SRC --> PLATFORM

    PLATFORM -->|Unix/Linux/macOS| AUTOCONF
    AUTOCONF --> CONFIGURE
    CONFIGURE --> MAKEFILE
    MAKEFILE --> MAKE
    MAKE --> MAKE_TEST
    MAKE_TEST --> MAKE_INSTALL
    MAKE_INSTALL --> UNIX_OUT

    PLATFORM -->|Windows| GET_EXT
    GET_EXT --> BUILD_BAT
    BUILD_BAT --> MSBUILD
    MSBUILD --> RT_TEST
    RT_TEST --> MSI
    MSI --> WIN_OUT

    style PLATFORM fill:#fff3e0
    style UNIX_OUT fill:#c8e6c9
    style WIN_OUT fill:#c8e6c9
```

---

## 3. 构建工具链

### 3.1 构建工具层次结构

```mermaid
graph TB
    subgraph "构建工具链 Build Toolchain"
        direction LR
        
        subgraph "代码生成工具"
            PEGEN[pegen<br/>PEG解析器生成器]
            AST_GEN[ASDL生成器<br/>ast.py]
            FREEZE[_freeze_module<br/>冻结模块工具]
        end

        subgraph "编译工具"
            CC[C编译器<br/>gcc/clang/MSVC]
            LINK[链接器<br/>ld/link.exe]
            AR[归档工具<br/>ar/lib.exe]
        end

        subgraph "构建系统"
            MAKE_TOOL[make<br/>Unix构建]
            MSBUILD_TOOL[MSBuild<br/>Windows构建]
            NINJA[ninja<br/>可选构建工具]
        end

        subgraph "配置工具"
            AUTOCONF_TOOL[autoconf<br/>配置脚本生成]
            CMAKE_TOOL[cmake<br/>可选配置工具]
        end
    end

    subgraph "引导依赖"
        BOOT_PYTHON[引导Python<br/>用于运行生成脚本]
    end

    BOOT_PYTHON --> PEGEN
    BOOT_PYTHON --> AST_GEN
    BOOT_PYTHON --> FREEZE

    PEGEN --> CC
    AST_GEN --> CC
    FREEZE --> CC

    CC --> LINK
    CC --> AR

    AUTOCONF_TOOL --> MAKE_TOOL
    MAKE_TOOL --> CC
    MSBUILD_TOOL --> CC

    style BOOT_PYTHON fill:#fff9c4
    style CC fill:#ffccbc
    style MAKE_TOOL fill:#b3e5fc
    style MSBUILD_TOOL fill:#b3e5fc
```

### 3.2 构建工具说明

| 工具类别 | Unix/Linux/macOS | Windows | 说明 |
|---------|------------------|---------|------|
| 编译器 | gcc, clang | MSVC (cl.exe) | C源代码编译 |
| 链接器 | ld | link.exe | 目标文件链接 |
| 构建系统 | make | MSBuild | 构建编排 |
| 配置工具 | autoconf, configure | build.bat | 环境检测与配置 |
| 包管理 | apt, yum, brew | NuGet | 外部依赖获取 |

---

## 4. 代码生成流程

### 4.1 代码生成步骤详解

```mermaid
graph LR
    subgraph "输入文件"
        GRAMMAR[Grammar/python.gram<br/>PEG语法定义]
        TOKENS[Grammar/Tokens<br/>词法单元]
        ASDL[Parser/Python.asdl<br/>AST定义]
        BYTECODE[Python/bytecodes.c<br/>字节码定义]
        PY_BOOT[Lib/*.py<br/>启动模块]
    end

    subgraph "生成工具"
        PEGEN_TOOL[pegen<br/>Tools/peg_generator/]
        ASDL_TOOL[asdl_c.py<br/>Parser/asdl_c.py]
        FREEZE_TOOL[_freeze_module]
    end

    subgraph "生成产物"
        PARSER_C[Parser/parser.c<br/>解析器代码]
        TOKEN_C[Parser/token.c<br/>词法分析]
        TOKEN_H[Include/token.h<br/>Token定义]
        AST_C[Python/Python-ast.c<br/>AST实现]
        OPCODE_H[Include/opcode.h<br/>操作码定义]
        FROZEN_C[Python/frozen.c<br/>冻结模块]
    end

    GRAMMAR --> PEGEN_TOOL
    TOKENS --> PEGEN_TOOL
    PEGEN_TOOL --> PARSER_C
    PEGEN_TOOL --> TOKEN_C
    PEGEN_TOOL --> TOKEN_H

    ASDL --> ASDL_TOOL
    ASDL_TOOL --> AST_C

    BYTECODE --> OPCODE_H
    PY_BOOT --> FREEZE_TOOL
    FREEZE_TOOL --> FROZEN_C

    style GRAMMAR fill:#fff3e0
    style PARSER_C fill:#c8e6c9
    style AST_C fill:#c8e6c9
```

### 4.2 代码生成说明表

| 生成步骤 | 输入文件 | 输出文件 | 生成工具 | 说明 |
|---------|---------|---------|---------|------|
| 解析器生成 | `Grammar/python.gram` | `Parser/parser.c` | pegen | 生成PEG解析器 |
| Token生成 | `Grammar/Tokens` | `Parser/token.c`, `Include/token.h` | pegen | 生成词法单元定义 |
| AST生成 | `Parser/Python.asdl` | `Python/Python-ast.c` | asdl_c.py | 生成AST节点实现 |
| 操作码生成 | `Python/bytecodes.c` | `Include/opcode.h` | 内部脚本 | 生成字节码操作码 |
| 冻结模块 | `Lib/importlib/_bootstrap.py` 等 | `Python/frozen.c` | _freeze_module | 将核心模块编译为字节码 |

---

## 5. Windows 构建系统

### 5.1 Windows 构建架构

```mermaid
graph TB
    subgraph "构建入口 Build Entry"
        BUILD_BAT[build.bat<br/>主构建脚本]
        ENV_BAT[env.bat<br/>环境设置]
        GET_EXT[get_externals.bat<br/>获取外部依赖]
    end

    subgraph "解决方案 Solution"
        SLN[pcbuild.sln<br/>Visual Studio解决方案]
    end

    subgraph "核心项目 Core Projects"
        PYCORE[pythoncore.vcxproj<br/>Python核心DLL<br/>python314.dll]
        PYEXE[python.vcxproj<br/>Python可执行文件<br/>python.exe]
        PYW[pythonw.vcxproj<br/>无窗口版本<br/>pythonw.exe]
        PY3DLL[python3dll.vcxproj<br/>稳定ABI DLL<br/>python3.dll]
    end

    subgraph "扩展模块项目 Extension Projects"
        direction LR
        EXT_IO[_io.vcxproj]
        EXT_JSON[_json.vcxproj]
        EXT_SSL[_ssl.vcxproj]
        EXT_SQLITE[_sqlite3.vcxproj]
        EXT_CTYPES[_ctypes.vcxproj]
        EXT_ASYNCIO[_asyncio.vcxproj]
        EXT_OTHER[其他扩展...]
    end

    subgraph "外部依赖项目 External Dependencies"
        OPENSSL[openssl.vcxproj<br/>OpenSSL库]
        TCL[tcl.vcxproj<br/>Tcl解释器]
        TK[tk.vcxproj<br/>Tk GUI]
        SQLITE[sqlite3.vcxproj<br/>SQLite数据库]
        BZ2[_bz2.vcxproj<br/>bzip2压缩]
        LZMA[liblzma.vcxproj<br/>LZMA压缩]
        ZSTD[_zstd.vcxproj<br/>Zstandard压缩]
    end

    subgraph "工具项目 Tool Projects"
        FREEZE[_freeze_module.vcxproj<br/>冻结模块工具]
        TESTEMBED[_testembed.vcxproj<br/>嵌入测试]
        LAUNCHER[pylauncher.vcxproj<br/>Python启动器]
    end

    BUILD_BAT --> ENV_BAT
    BUILD_BAT --> GET_EXT
    BUILD_BAT --> SLN

    GET_EXT --> OPENSSL
    GET_EXT --> TCL
    GET_EXT --> TK
    GET_EXT --> SQLITE

    SLN --> PYCORE
    SLN --> PYEXE
    SLN --> PYW
    SLN --> PY3DLL
    SLN --> EXT_IO
    SLN --> EXT_JSON
    SLN --> EXT_SSL
    SLN --> EXT_SQLITE
    SLN --> EXT_CTYPES
    SLN --> EXT_ASYNCIO
    SLN --> EXT_OTHER
    SLN --> FREEZE
    SLN --> TESTEMBED
    SLN --> LAUNCHER

    PYEXE --> PYCORE
    PYW --> PYCORE
    PY3DLL --> PYCORE

    EXT_IO --> PYCORE
    EXT_JSON --> PYCORE
    EXT_SSL --> PYCORE
    EXT_SSL --> OPENSSL
    EXT_SQLITE --> PYCORE
    EXT_SQLITE --> SQLITE
    EXT_CTYPES --> PYCORE

    style BUILD_BAT fill:#81c784
    style SLN fill:#64b5f6
    style PYCORE fill:#ffb74d
    style PYEXE fill:#ffb74d
```

### 5.2 Windows 构建配置

```mermaid
graph LR
    subgraph "构建配置 Build Configurations"
        DEBUG[Debug<br/>调试版本<br/>_d后缀]
        RELEASE[Release<br/>发布版本]
        PGINST[PGInstrument<br/>PGO插桩]
        PGUPDATE[PGUpdate<br/>PGO优化]
    end

    subgraph "目标平台 Target Platforms"
        WIN32[Win32<br/>x86 32位]
        X64[x64<br/>AMD64 64位]
        ARM64[ARM64<br/>ARM 64位]
    end

    subgraph "输出目录 Output Directories"
        OUT_WIN32[win32/]
        OUT_AMD64[amd64/]
        OUT_ARM64[arm64/]
    end

    DEBUG --> WIN32
    DEBUG --> X64
    RELEASE --> WIN32
    RELEASE --> X64
    RELEASE --> ARM64
    PGINST --> X64
    PGUPDATE --> X64

    WIN32 --> OUT_WIN32
    X64 --> OUT_AMD64
    ARM64 --> OUT_ARM64

    style DEBUG fill:#ef5350
    style RELEASE fill:#66bb6a
    style PGINST fill:#ffa726
    style PGUPDATE fill:#42a5f5
```

### 5.3 Windows 构建命令

```mermaid
graph TB
    subgraph "常用构建命令"
        CMD1[build.bat<br/>默认构建<br/>x64 Release]
        CMD2[build.bat -d<br/>调试构建]
        CMD3[build.bat -p Win32<br/>32位构建]
        CMD4[build.bat --pgo<br/>PGO优化构建]
        CMD5[build.bat -r<br/>重新构建]
    end

    subgraph "测试命令"
        TEST1[rt.bat<br/>运行测试]
        TEST2[rt.bat -q<br/>快速测试]
        TEST3[rt.bat -d<br/>调试版本测试]
    end

    CMD1 --> OUT1[amd64/python.exe]
    CMD2 --> OUT2[amd64/python_d.exe]
    CMD3 --> OUT3[win32/python.exe]
    CMD4 --> OUT4[amd64/python.exe<br/>优化版本]

    style CMD1 fill:#c8e6c9
    style CMD4 fill:#fff9c4
```

---

## 6. Unix 构建系统

### 6.1 Unix 构建架构

```mermaid
graph TB
    subgraph "配置阶段 Configuration Phase"
        CONFIGURE_AC[configure.ac<br/>Autoconf输入]
        AUTOCONF[autoconf<br/>生成configure]
        CONFIGURE[./configure<br/>配置脚本]
        
        subgraph "配置检测"
            CHECK_CC[检测编译器<br/>CC/CFLAGS]
            CHECK_DEPS[检测依赖库<br/>--with-xxx]
            CHECK_PLATFORM[检测平台特性<br/>uname, pkg-config]
        end
        
        GEN_MAKEFILE[生成Makefile]
        GEN_PYCONFIG[生成pyconfig.h<br/>平台配置头文件]
        GEN_MODULE[生成Modules/Setup<br/>扩展模块配置]
    end

    subgraph "编译阶段 Compilation Phase"
        MAKEFILE[Makefile]
        MAKE[make]
        
        subgraph "编译目标"
            COMPILE_CORE[编译核心<br/>Python/ Objects/]
            COMPILE_PARSER[编译解析器<br/>Parser/]
            COMPILE_MODULES[编译扩展<br/>Modules/]
        end
        
        LINK[链接]
    end

    subgraph "安装阶段 Installation Phase"
        MAKE_INSTALL[make install]
        MAKE_ALTINSTALL[make altinstall]
        
        subgraph "安装目标"
            BIN[/usr/local/bin/]
            LIB[/usr/local/lib/]
            INCLUDE[/usr/local/include/]
            STDLIB[/usr/local/lib/python3.x/]
        end
    end

    CONFIGURE_AC --> AUTOCONF
    AUTOCONF --> CONFIGURE
    CONFIGURE --> CHECK_CC
    CONFIGURE --> CHECK_DEPS
    CONFIGURE --> CHECK_PLATFORM
    CHECK_CC --> GEN_MAKEFILE
    CHECK_DEPS --> GEN_MAKEFILE
    CHECK_PLATFORM --> GEN_PYCONFIG
    GEN_MAKEFILE --> MAKEFILE
    GEN_PYCONFIG --> COMPILE_CORE

    MAKEFILE --> MAKE
    MAKE --> COMPILE_CORE
    MAKE --> COMPILE_PARSER
    MAKE --> COMPILE_MODULES
    COMPILE_CORE --> LINK
    COMPILE_PARSER --> LINK
    COMPILE_MODULES --> LINK

    LINK --> MAKE_INSTALL
    LINK --> MAKE_ALTINSTALL
    MAKE_INSTALL --> BIN
    MAKE_INSTALL --> LIB
    MAKE_INSTALL --> INCLUDE
    MAKE_INSTALL --> STDLIB

    style CONFIGURE fill:#64b5f6
    style MAKE fill:#81c784
    style MAKE_INSTALL fill:#ba68c8
```

### 6.2 Unix 构建流程详解

```mermaid
sequenceDiagram
    participant Dev as 开发者
    participant Conf as configure
    participant Make as make
    participant CC as 编译器
    participant Link as 链接器
    participant Test as 测试套件

    Dev->>Conf: ./configure [options]
    Conf->>Conf: 检测编译器
    Conf->>Conf: 检测依赖库
    Conf->>Conf: 检测平台特性
    Conf->>Conf: 生成Makefile
    Conf->>Conf: 生成pyconfig.h
    Conf-->>Dev: 配置完成

    Dev->>Make: make
    Make->>CC: 编译C源文件
    CC-->>Make: .o目标文件
    Make->>Link: 链接目标文件
    Link-->>Make: python可执行文件
    Make-->>Dev: 构建完成

    Dev->>Make: make test
    Make->>Test: 运行测试套件
    Test-->>Dev: 测试结果

    Dev->>Make: make install
    Make->>Make: 安装到目标目录
    Make-->>Dev: 安装完成
```

### 6.3 常用配置选项

| 选项 | 说明 | 示例 |
|------|------|------|
| `--prefix=DIR` | 安装目录 | `--prefix=/usr/local` |
| `--enable-optimizations` | 启用PGO优化 | 提升性能20-30% |
| `--with-pydebug` | 启用调试模式 | 开发调试用 |
| `--enable-shared` | 构建共享库 | 生成libpython.so |
| `--with-openssl=DIR` | 指定OpenSSL路径 | 自定义SSL库 |
| `--with-lto` | 启用LTO优化 | 链接时优化 |
| `--disable-gil` | 构建自由线程版本 | 实验性无GIL版本 |

---

## 7. 外部依赖管理

### 7.1 外部依赖关系图

```mermaid
graph TB
    subgraph "Python核心"
        PYCORE[pythoncore<br/>核心解释器]
    end

    subgraph "必需依赖 Required Dependencies"
        ZLIB[zlib-ng<br/>压缩库<br/>内置]
    end

    subgraph "可选依赖 Optional Dependencies"
        OPENSSL[OpenSSL<br/>SSL/TLS支持]
        SQLITE[SQLite<br/>数据库支持]
        BZ2[bzip2<br/>bz2压缩]
        LZMA[liblzma<br/>xz压缩]
        ZSTD[zstandard<br/>zst压缩]
        TCLTK[Tcl/Tk<br/>GUI支持]
        LIBFFI[libffi<br/>ctypes支持]
    end

    subgraph "扩展模块 Extension Modules"
        _SSL[_ssl]
        _SQLITE[_sqlite3]
        _BZ2[_bz2]
        _LZMA[_lzma]
        _ZSTD[_zstd]
        _TKINTER[_tkinter]
        _CTYPES[_ctypes]
    end

    PYCORE --> ZLIB

    OPENSSL --> _SSL
    SQLITE --> _SQLITE
    BZ2 --> _BZ2
    LZMA --> _LZMA
    ZSTD --> _ZSTD
    TCLTK --> _TKINTER
    LIBFFI --> _CTYPES

    _SSL --> PYCORE
    _SQLITE --> PYCORE
    _BZ2 --> PYCORE
    _LZMA --> PYCORE
    _ZSTD --> PYCORE
    _TKINTER --> PYCORE
    _CTYPES --> PYCORE

    style PYCORE fill:#ffb74d
    style OPENSSL fill:#81c784
    style SQLITE fill:#81c784
```

### 7.2 依赖获取方式

| 平台 | 获取方式 | 存储位置 |
|------|---------|---------|
| Windows | `get_externals.bat` | `externals/` 目录 |
| Unix | 系统包管理器 | 系统库目录 |
| macOS | Homebrew 或内置 | `/usr/local/` |

---

## 8. 构建产物

### 8.1 构建产物结构

```mermaid
graph TB
    subgraph "Windows 构建产物"
        direction LR
        WIN_PY[python.exe<br/>主解释器]
        WIN_PYW[pythonw.exe<br/>无窗口版本]
        WIN_DLL[python314.dll<br/>核心库]
        WIN_PYD[*.pyd<br/>扩展模块]
        WIN_LIB[Lib/<br/>标准库]
    end

    subgraph "Unix 构建产物"
        direction LR
        UNIX_PY[python3.14<br/>主解释器]
        UNIX_SO[libpython3.14.so<br/>共享库]
        UNIX_A[libpython3.14.a<br/>静态库]
        UNIX_EXT[*.so<br/>扩展模块]
        UNIX_LIB[Lib/<br/>标准库]
    end

    subgraph "安装包产物"
        MSI[Windows MSI<br/>Tools/msi/]
        RPM[RPM包<br/>可选]
        DEB[DEB包<br/>可选]
    end

    style WIN_PY fill:#c8e6c9
    style UNIX_PY fill:#c8e6c9
```

### 8.2 产物说明

| 产物类型 | Windows | Unix/Linux | 说明 |
|---------|---------|------------|------|
| 主解释器 | python.exe | python3.14 | 命令行解释器 |
| 核心库 | python314.dll | libpython3.14.so | Python核心功能 |
| 扩展模块 | *.pyd | *.so | C扩展模块 |
| 标准库 | Lib/*.py | Lib/*.py | Python标准库 |
| 头文件 | Include/*.h | /usr/local/include/ | C API头文件 |

---

## 9. 构建流程最佳实践

### 9.1 开发构建流程

```mermaid
graph LR
    START[开始开发] --> CLEAN[清理构建]
    CLEAN --> CONFIG[配置项目]
    CONFIG --> BUILD[构建项目]
    BUILD --> TEST[运行测试]
    TEST --> PASS{测试通过?}
    PASS -->|是| DEV[继续开发]
    PASS -->|否| DEBUG[调试修复]
    DEBUG --> BUILD
    DEV --> COMMIT[提交代码]
    COMMIT --> END[结束]

    style START fill:#c8e6c9
    style END fill:#c8e6c9
    style PASS fill:#fff9c4
```

### 9.2 构建命令速查

**Windows 平台：**

```powershell
# 首次构建
PCbuild\build.bat

# 调试构建
PCbuild\build.bat -d

# 完整重建
PCbuild\build.bat -r

# 运行测试
PCbuild\rt.bat -q

# PGO优化构建
PCbuild\build.bat --pgo
```

**Unix/Linux/macOS 平台：**

```bash
# 首次构建
./configure
make

# 调试构建
./configure --with-pydebug
make

# 完整重建
make clean
make

# 运行测试
make test

# PGO优化构建
./configure --enable-optimizations
make

# 安装
sudo make install
```

---

## 10. 构建系统文件索引

### 10.1 Windows 构建文件

| 文件/目录 | 说明 |
|----------|------|
| `PCbuild/build.bat` | 主构建脚本 |
| `PCbuild/pcbuild.sln` | VS解决方案 |
| `PCbuild/*.vcxproj` | 项目文件 |
| `PCbuild/python.props` | 公共属性 |
| `PCbuild/get_externals.bat` | 获取外部依赖 |
| `PCbuild/rt.bat` | 运行测试脚本 |
| `PC/*.c` | Windows平台代码 |
| `PC/pyconfig.h` | Windows配置头文件 |

### 10.2 Unix 构建文件

| 文件/目录 | 说明 |
|----------|------|
| `configure.ac` | Autoconf输入 |
| `configure` | 配置脚本（生成） |
| `Makefile.pre.in` | Makefile模板 |
| `Modules/Setup` | 扩展模块配置 |
| `Modules/makesetup` | 模块配置脚本 |
| `pyconfig.h.in` | 配置头文件模板 |

---

## 参考资料

- [CPython 构建指南](https://devguide.python.org/getting-started/setup-building/)
- [Windows 构建说明](https://github.com/python/cpython/blob/main/PCbuild/readme.txt)
- [Unix 构建说明](https://github.com/python/cpython/blob/main/README.rst)
- [PEP 617 - 新PEG解析器](https://www.python.org/dev/peps/pep-0617/)
- [Profile Guided Optimization](https://devguide.python.org/optimization/)
