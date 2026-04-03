# CPython 部署模型 (Deployment Model)

本文档描述 CPython 项目在 4+1 视图中部署视图的**部署模型**，重点描述 Linux 系统下的部署场景、运行时环境和部署方式。

---

## 1. 部署模型概述

部署模型描述了 CPython 在 Linux 系统上的部署方式、运行时环境组成以及不同部署场景下的配置，包括：

- **部署场景**：系统级安装、用户级安装、虚拟环境、容器化部署
- **运行时组件**：解释器、标准库、扩展模块、第三方包
- **部署工具**：pip、venv、ensurepip、系统包管理器

---

## 2. Linux 部署模型总览

```mermaid
graph TB
    subgraph "部署场景 Deployment Scenarios"
        direction LR
        
        subgraph "系统级安装 System-wide"
            SYS_BIN[/usr/bin/python3<br/>系统解释器]
            SYS_LIB[/usr/lib/python3.x/<br/>系统标准库]
            SYS_PKG[系统包管理器<br/>apt/yum/dnf]
        end
        
        subgraph "用户级安装 User Installation"
            USER_BIN[~/.local/bin/<br/>用户可执行文件]
            USER_LIB[~/.local/lib/python3.x/<br/>用户包]
            USER_PIP[pip install --user<br/>用户级安装]
        end
        
        subgraph "虚拟环境 Virtual Environment"
            VENV_DIR[venv/<br/>虚拟环境目录]
            VENV_PY[venv/bin/python<br/>虚拟环境解释器]
            VENV_PACKAGES[venv/lib/python3.x/<br/>site-packages]
        end
        
        subgraph "容器化部署 Container"
            DOCKER[Docker容器]
            CONTAINER_PY[容器内Python环境]
            APP[应用程序]
        end
    end

    subgraph "运行时组件 Runtime Components"
        INTERPRETER[Python解释器<br/>python3.x]
        STDLIB[标准库<br/>Lib/]
        EXT_MODULES[扩展模块<br/>*.so]
        THIRD_PARTY[第三方包<br/>site-packages]
    end

    SYS_BIN --> INTERPRETER
    SYS_LIB --> STDLIB
    USER_LIB --> THIRD_PARTY
    VENV_PACKAGES --> THIRD_PARTY
    VENV_PY --> INTERPRETER
    CONTAINER_PY --> INTERPRETER

    style SYS_BIN fill:#c8e6c9
    style VENV_DIR fill:#bbdefb
    style DOCKER fill:#ffccbc
    style INTERPRETER fill:#fff9c4
```

---

## 3. 部署场景详解

### 3.1 系统级安装

```mermaid
graph TB
    subgraph "系统级安装 System-wide Installation"
        direction TB
        
        subgraph "安装命令"
            CONFIGURE[./configure<br/>--prefix=/usr]
            MAKE[make]
            INSTALL[sudo make install]
        end
        
        subgraph "文件布局 File Layout"
            BIN_DIR[/usr/bin/<br/>python3 → python3.14]
            LIB_DIR[/usr/lib/<br/>libpython3.14.so<br/>python3.14/]
            INCLUDE_DIR[/usr/include/<br/>python3.14/]
            MAN_DIR[/usr/share/man/man1/<br/>python3.1]
        end
        
        subgraph "标准库目录"
            STDLIB[/usr/lib/python3.14/<br/>标准库.py文件]
            DYNLOAD[/usr/lib/python3.14/<br/>lib-dynload/<br/>扩展模块.so]
            SITE_PKGS[/usr/lib/python3.14/<br/>site-packages/<br/>第三方包]
        end
    end

    CONFIGURE --> MAKE
    MAKE --> INSTALL
    INSTALL --> BIN_DIR
    INSTALL --> LIB_DIR
    INSTALL --> INCLUDE_DIR
    INSTALL --> MAN_DIR
    
    LIB_DIR --> STDLIB
    LIB_DIR --> DYNLOAD
    LIB_DIR --> SITE_PKGS

    style BIN_DIR fill:#c8e6c9
    style LIB_DIR fill:#c8e6c9
    style STDLIB fill:#bbdefb
```

### 3.2 用户级安装

```mermaid
graph LR
    subgraph "用户级安装 User Installation"
        direction TB
        
        subgraph "安装方式"
            PIP_USER[pip install --user]
            ENSUREPIP_USER[python -m ensurepip<br/>--user]
        end
        
        subgraph "安装位置"
            USER_BASE[~/.local/<br/>用户基础目录]
            USER_BIN[~/.local/bin/<br/>可执行文件]
            USER_LIB[~/.local/lib/python3.x/<br/>site-packages/]
            USER_INCLUDE[~/.local/include/python3.x/<br/>头文件]
        end
        
        subgraph "环境变量"
            PY_USER_BASE[PYTHONUSERBASE<br/>自定义用户目录]
            PY_USER_SITE[PYTHONNOUSERSITE<br/>禁用用户site]
        end
    end

    PIP_USER --> USER_LIB
    ENSUREPIP_USER --> USER_LIB
    USER_BASE --> USER_BIN
    USER_BASE --> USER_LIB
    USER_BASE --> USER_INCLUDE
    PY_USER_BASE --> USER_BASE

    style USER_BASE fill:#c8e6c9
    style USER_LIB fill:#bbdefb
```

### 3.3 虚拟环境

```mermaid
graph TB
    subgraph "虚拟环境 Virtual Environment"
        direction TB
        
        subgraph "创建方式"
            VENV_CMD[python -m venv myenv]
            VENV_CUSTOM[python -m venv<br/>--without-pip<br/>--copies]
        end
        
        subgraph "目录结构"
            VENV_ROOT[myenv/<br/>虚拟环境根目录]
            VENV_BIN[myenv/bin/<br/>python → 系统python<br/>pip<br/>activate]
            VENV_LIB[myenv/lib/python3.x/<br/>site-packages/]
            VENV_CFG[myenv/pyvenv.cfg<br/>配置文件]
        end
        
        subgraph "激活机制"
            ACTIVATE[source bin/activate]
            PATH_MOD[修改PATH<br/>VIRTUAL_ENV变量]
            PY_PATH[修改sys.path<br/>隔离环境]
        end
    end

    VENV_CMD --> VENV_ROOT
    VENV_ROOT --> VENV_BIN
    VENV_ROOT --> VENV_LIB
    VENV_ROOT --> VENV_CFG
    
    ACTIVATE --> PATH_MOD
    PATH_MOD --> PY_PATH

    style VENV_ROOT fill:#bbdefb
    style VENV_BIN fill:#c8e6c9
    style VENV_LIB fill:#fff9c4
```

### 3.4 容器化部署

```mermaid
graph TB
    subgraph "容器化部署 Container Deployment"
        direction TB
        
        subgraph "Dockerfile示例"
            BASE[FROM python:3.14-slim]
            WORKDIR[WORKDIR /app]
            COPY_REQ[COPY requirements.txt .]
            INSTALL_DEP[RUN pip install<br/>--no-cache-dir -r<br/>requirements.txt]
            COPY_APP[COPY . .]
            CMD[CMD python main.py]
        end
        
        subgraph "镜像层 Image Layers"
            LAYER_BASE[基础层<br/>Debian/Alpine]
            LAYER_PY[Python运行时层<br/>解释器+标准库]
            LAYER_DEP[依赖层<br/>第三方包]
            LAYER_APP[应用层<br/>应用代码]
        end
        
        subgraph "部署方式"
            SINGLE[单容器部署<br/>简单应用]
            COMPOSE[Docker Compose<br/>多服务编排]
            K8S[Kubernetes<br/>大规模集群]
        end
    end

    BASE --> LAYER_BASE
    LAYER_BASE --> LAYER_PY
    INSTALL_DEP --> LAYER_DEP
    COPY_APP --> LAYER_APP
    
    LAYER_APP --> SINGLE
    LAYER_APP --> COMPOSE
    LAYER_APP --> K8S

    style BASE fill:#ffccbc
    style LAYER_PY fill:#c8e6c9
    style LAYER_DEP fill:#bbdefb
    style LAYER_APP fill:#fff9c4
```

---

## 4. 运行时环境组成

### 4.1 运行时组件关系

```mermaid
graph TB
    subgraph "Python运行时环境 Python Runtime"
        direction TB
        
        subgraph "核心组件 Core Components"
            PYTHON_EXE[python3.x<br/>解释器可执行文件]
            LIBPYTHON[libpython3.x.so<br/>核心共享库]
            PYTHON_CORE[Python核心<br/>解释器循环<br/>对象系统<br/>内存管理]
        end
        
        subgraph "标准库 Standard Library"
            STDLIB_PY[纯Python模块<br/>*.py文件]
            STDLIB_C[C扩展模块<br/>_ssl.so<br/>_sqlite3.so<br/>_ctypes.so]
            STDLIB_FROZEN[冻结模块<br/>importlib<br/>zipimport]
        end
        
        subgraph "第三方生态 Third-party Ecosystem"
            SITE_PKGS[site-packages/<br/>第三方包目录]
            PIP_PKG[pip安装的包<br/>*.whl, *.tar.gz]
            LOCAL_PKG[本地开发的包<br/>开发模式安装]
        end
        
        subgraph "配置文件 Configuration"
            PYCONFIG[pyconfig.h<br/>编译配置]
            MAKEFILE_CFG[Makefile<br/>构建配置]
            SYSCONFIG[_sysconfigdata.py<br/>安装配置]
        end
    end

    PYTHON_EXE --> LIBPYTHON
    LIBPYTHON --> PYTHON_CORE
    
    PYTHON_CORE --> STDLIB_PY
    PYTHON_CORE --> STDLIB_C
    PYTHON_CORE --> STDLIB_FROZEN
    
    STDLIB_PY --> SITE_PKGS
    STDLIB_C --> SITE_PKGS
    
    SITE_PKGS --> PIP_PKG
    SITE_PKGS --> LOCAL_PKG
    
    PYCONFIG --> SYSCONFIG
    MAKEFILE_CFG --> SYSCONFIG

    style PYTHON_EXE fill:#c8e6c9
    style PYTHON_CORE fill:#fff9c4
    style STDLIB_PY fill:#bbdefb
    style SITE_PKGS fill:#ffccbc
```

### 4.2 模块搜索路径

```mermaid
graph LR
    subgraph "sys.path 搜索顺序"
        direction TB
        
        P1[1. 脚本目录<br/>运行脚本的所在目录]
        P2[2. PYTHONPATH<br/>环境变量指定目录]
        P3[3. 标准库<br/>Lib/目录]
        P4[4. site-packages<br/>第三方包目录]
        P5[5. .pth文件<br/>额外路径配置]
    end

    subgraph "路径初始化"
        CALC_PATH[计算路径<br/>getpath.c]
        SITE_PY[site.py<br/>site-packages处理]
        USER_SITE[用户site目录<br/>~/.local/lib/]
    end

    CALC_PATH --> P1
    CALC_PATH --> P2
    CALC_PATH --> P3
    SITE_PY --> P4
    SITE_PY --> P5
    SITE_PY --> USER_SITE

    style P1 fill:#c8e6c9
    style P3 fill:#bbdefb
    style P4 fill:#fff9c4
```

---

## 5. 部署工具链

### 5.1 包管理工具

```mermaid
graph TB
    subgraph "包管理工具 Package Management Tools"
        direction LR
        
        subgraph "pip - 标准包管理器"
            PIP_INSTALL[pip install<br/>安装包]
            PIP_UNINSTALL[pip uninstall<br/>卸载包]
            PIP_LIST[pip list<br/>列出已安装包]
            PIP_FREEZE[pip freeze<br/>导出依赖]
            PIP_DOWNLOAD[pip download<br/>下载包]
        end
        
        subgraph "ensurepip - 引导pip"
            ENSURE_BOOT[python -m ensurepip<br/>引导安装pip]
            ENSURE_UPGRADE[--upgrade<br/>升级pip]
            ENSURE_DEFAULT[--default-pip<br/>安装默认pip]
        end
        
        subgraph "venv - 虚拟环境"
            VENV_CREATE[python -m venv<br/>创建虚拟环境]
            VENV_CLEAR[--clear<br/>清空环境]
            VENV_UPGRADE[--upgrade<br/>升级环境]
        end
    end

    ENSURE_BOOT --> PIP_INSTALL
    VENV_CREATE --> ENSURE_BOOT

    style PIP_INSTALL fill:#c8e6c9
    style ENSURE_BOOT fill:#bbdefb
    style VENV_CREATE fill:#fff9c4
```

### 5.2 系统包管理器集成

```mermaid
graph LR
    subgraph "Linux发行版包管理"
        direction TB
        
        subgraph "Debian/Ubuntu"
            APT[apt]
            APT_INSTALL[apt install python3]
            APT_PKG[python3<br/>python3-pip<br/>python3-venv]
        end
        
        subgraph "RHEL/CentOS/Fedora"
            DNF[dnf/yum]
            DNF_INSTALL[dnf install python3]
            DNF_PKG[python3<br/>python3-pip<br/>python3-devel]
        end
        
        subgraph "Arch Linux"
            PACMAN[pacman]
            PACMAN_INSTALL[pacman -S python]
            PACMAN_PKG[python<br/>python-pip<br/>python-virtualenv]
        end
    end

    APT --> APT_INSTALL
    APT_INSTALL --> APT_PKG
    
    DNF --> DNF_INSTALL
    DNF_INSTALL --> DNF_PKG
    
    PACMAN --> PACMAN_INSTALL
    PACMAN_INSTALL --> PACMAN_PKG

    style APT fill:#c8e6c9
    style DNF fill:#bbdefb
    style PACMAN fill:#fff9c4
```

---

## 6. 安装目录结构详解

### 6.1 posix_prefix 安装方案

```
{prefix}/
├── bin/                          # scripts路径
│   ├── python3 -> python3.14     # 版本化链接
│   ├── python3.14                # 主解释器
│   ├── python3.14-config         # 配置脚本
│   ├── pip3                      # pip命令
│   ├── pip3.14
│   ├── idle3                     # IDLE编辑器
│   └── pydoc3                    # 文档工具
│
├── lib/                          # stdlib/platstdlib路径
│   ├── libpython3.14.so          # 共享库
│   ├── libpython3.14.a           # 静态库
│   │
│   └── python3.14/               # 标准库根目录
│       ├── __future__.py
│       ├── abc.py
│       ├── asyncio/              # 异步IO模块
│       ├── collections/          # 集合模块
│       ├── email/                # 邮件模块
│       ├── encodings/            # 编码模块
│       ├── ensurepip/            # pip引导模块
│       ├── html/                 # HTML处理
│       ├── http/                 # HTTP协议
│       ├── json/                 # JSON处理
│       ├── logging/              # 日志模块
│       ├── multiprocessing/      # 多进程
│       ├── re/                   # 正则表达式
│       ├── sqlite3/              # SQLite数据库
│       ├── tkinter/              # Tk GUI
│       ├── unittest/             # 单元测试
│       ├── urllib/               # URL处理
│       ├── venv/                 # 虚拟环境
│       │
│       ├── lib-dynload/          # platlib路径
│       │   ├── _asyncio.cpython-314-*.so
│       │   ├── _bz2.cpython-314-*.so
│       │   ├── _ctypes.cpython-314-*.so
│       │   ├── _hashlib.cpython-314-*.so
│       │   ├── _json.cpython-314-*.so
│       │   ├── _sqlite3.cpython-314-*.so
│       │   ├── _ssl.cpython-314-*.so
│       │   └── ...
│       │
│       ├── site-packages/        # purelib/platlib路径
│       │   ├── pip/              # pip包
│       │   ├── setuptools/       # setuptools包
│       │   └── ...               # 其他第三方包
│       │
│       └── config-3.14-*/        # 配置目录
│           ├── Makefile          # 构建配置
│           ├── Setup             # 模块配置
│           └── python-config.py  # 配置脚本
│
├── include/                      # include/platinclude路径
│   └── python3.14/               # C API头文件
│       ├── Python.h              # 主头文件
│       ├── pyconfig.h            # 平台配置
│       ├── object.h              # 对象系统
│       ├── pyerrors.h            # 异常定义
│       ├── modsupport.h          # 模块支持
│       └── ...
│
└── lib/
    └── pkgconfig/                # pkg-config文件
        ├── python-3.14.pc        # Python配置
        └── python-3.14-embed.pc  # 嵌入配置
```

### 6.2 安装路径变量说明

| 路径标识 | 说明 | 示例路径 |
|---------|------|---------|
| `stdlib` | 平台无关标准库 | `{prefix}/lib/python3.14` |
| `platstdlib` | 平台相关标准库 | `{prefix}/lib/python3.14` |
| `purelib` | 纯Python第三方包 | `{prefix}/lib/python3.14/site-packages` |
| `platlib` | 平台相关第三方包 | `{prefix}/lib/python3.14/site-packages` |
| `include` | C API头文件 | `{prefix}/include/python3.14` |
| `scripts` | 可执行脚本 | `{prefix}/bin` |
| `data` | 数据文件 | `{prefix}` |

---

## 7. 部署流程

### 7.1 从源码安装流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant Configure as configure
    participant Make as make
    participant Install as make install
    participant Ensurepip as ensurepip
    participant FS as 文件系统

    User->>Configure: ./configure --prefix=/usr/local
    Configure->>Configure: 检测编译器
    Configure->>Configure: 检测依赖库
    Configure->>FS: 生成Makefile
    Configure->>FS: 生成pyconfig.h
    Configure-->>User: 配置完成

    User->>Make: make -j$(nproc)
    Make->>Make: 编译核心
    Make->>Make: 编译扩展模块
    Make->>Make: 链接可执行文件
    Make-->>User: 构建完成

    User->>Install: sudo make install
    Install->>FS: 安装解释器
    Install->>FS: 安装标准库
    Install->>FS: 安装头文件
    Install->>Ensurepip: 引导pip
    Ensurepip->>FS: 安装pip
    Install-->>User: 安装完成
```

### 7.2 虚拟环境创建流程

```mermaid
sequenceDiagram
    participant User as 用户
    participant CLI as 命令行
    participant Venv as venv模块
    participant Sys as 系统Python
    participant FS as 文件系统

    User->>CLI: python -m venv myenv
    CLI->>Venv: 创建虚拟环境
    Venv->>FS: 创建目录结构
    Venv->>FS: 创建pyvenv.cfg
    Venv->>FS: 创建符号链接/复制
    Venv->>Sys: 获取sysconfig信息
    Sys-->>Venv: 返回配置信息
    Venv->>FS: 写入配置
    Venv-->>CLI: 环境创建完成
    CLI-->>User: 完成

    User->>CLI: source myenv/bin/activate
    CLI->>CLI: 设置VIRTUAL_ENV
    CLI->>CLI: 修改PATH
    CLI->>CLI: 修改提示符
    CLI-->>User: 环境已激活
```

---

## 8. 部署最佳实践

### 8.1 生产环境部署建议

```mermaid
graph LR
    subgraph "生产环境部署检查清单"
        direction TB
        
        CHECK1[✓ 使用虚拟环境<br/>隔离依赖]
        CHECK2[✓ 锁定依赖版本<br/>requirements.txt]
        CHECK3[✓ 禁用用户site<br/>-s选项或PYTHONNOUSERSITE]
        CHECK4[✓ 优化字节码<br/>编译.pyc文件]
        CHECK5[✓ 安全配置<br/>限制文件权限]
        CHECK6[✓ 监控日志<br/>配置日志轮转]
    end

    CHECK1 --> CHECK2
    CHECK2 --> CHECK3
    CHECK3 --> CHECK4
    CHECK4 --> CHECK5
    CHECK5 --> CHECK6

    style CHECK1 fill:#c8e6c9
    style CHECK6 fill:#c8e6c9
```

### 8.2 常用部署命令

```bash
# 创建虚拟环境
python3 -m venv /path/to/venv

# 激活虚拟环境
source /path/to/venv/bin/activate

# 安装依赖
pip install -r requirements.txt

# 冻结依赖
pip freeze > requirements.txt

# 禁用用户site运行
python -s app.py

# 优化编译
python -m compileall -b /path/to/code

# 检查安全漏洞
pip install safety
safety check
```

---

## 参考资料

- [CPython 构建指南](https://devguide.python.org/getting-started/setup-building/)
- [Unix 安装文档](https://docs.python.org/3/using/unix.html)
- [sysconfig 模块文档](https://docs.python.org/3/library/sysconfig.html)
- [venv 模块文档](https://docs.python.org/3/library/venv.html)
- [ensurepip 模块文档](https://docs.python.org/3/library/ensurepip.html)
- [Python 打包用户指南](https://packaging.python.org/)
