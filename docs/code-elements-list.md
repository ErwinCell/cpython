# CPython 代码元素清单

根据开发视图中的代码模型图，整理 CPython 项目的代码元素清单。

---

## 代码元素清单表格

| 软件实现元素（服务/微服务/组件/模块） | 代码仓名称 | 代码元素名称（目录） |
|--------------------------------------|-----------|---------------------|
| **应用层 Application Layer** | | |
| Python解释器可执行文件 | cpython | Programs/ |
| Windows无窗口解释器 | cpython | PC/WinMain.c |
| 命令行工具 | cpython | Tools/scripts/ |
| **标准库层 Standard Library Layer** | | |
| 核心库 (builtins, sys, io) | cpython | Lib/ |
| 数据处理 (json, csv, re) | cpython | Lib/ |
| 网络通信 (http, socket, ssl) | cpython | Lib/ |
| 操作系统接口 (os, pathlib, subprocess) | cpython | Lib/ |
| 图形界面 (tkinter, idlelib) | cpython | Lib/tkinter/, Lib/idlelib/ |
| 测试框架 (unittest, test) | cpython | Lib/unittest/, Lib/test/ |
| **解释器核心层 Interpreter Core Layer** | | |
| Python运行时 | cpython | Python/pythonrun.c |
| 字节码求值循环 | cpython | Python/ceval.c |
| 编译器 | cpython | Python/compile.c |
| AST生成 | cpython | Python/ast.c |
| 导入系统 | cpython | Python/import.c |
| 垃圾回收 | cpython | Python/gc.c |
| 生命周期管理 | cpython | Python/pylifecycle.c |
| 符号表 | cpython | Python/symtable.c |
| **对象系统层 Object System Layer** | | |
| 对象基类 | cpython | Objects/object.c |
| 类型系统 | cpython | Objects/typeobject.c |
| 字典对象 | cpython | Objects/dictobject.c |
| 列表对象 | cpython | Objects/listobject.c |
| 字符串对象 | cpython | Objects/unicodeobject.c |
| 整数对象 | cpython | Objects/longobject.c |
| 函数对象 | cpython | Objects/funcobject.c |
| 类对象 | cpython | Objects/classobject.c |
| **解析器层 Parser Layer** | | |
| PEG解析器 | cpython | Parser/pegen.c |
| 词法分析器 | cpython | Parser/lexer.c |
| 词法单元 | cpython | Parser/token.c |
| 语法定义 | cpython | Grammar/python.gram |
| **内存管理层 Memory Management Layer** | | |
| 内存分配器 | cpython | Objects/obmalloc.c |
| 垃圾回收器 | cpython | Python/gc.c |
| **C扩展模块层 C Extension Layer** | | |
| _io模块 | cpython | Modules/_io/ |
| _json模块 | cpython | Modules/_json.c |
| _ssl模块 | cpython | Modules/_ssl.c |
| _sqlite3模块 | cpython | Modules/_sqlite/ |
| _sre正则引擎 | cpython | Modules/_sre/ |
| _ctypes模块 | cpython | Modules/_ctypes/ |
| _asyncio模块 | cpython | Modules/_asynciomodule.c |
| _thread模块 | cpython | Modules/_threadmodule.c |
| 其他扩展模块 | cpython | Modules/ |
| **平台抽象层 Platform Abstraction Layer** | | |
| Windows平台代码 | cpython | PC/ |
| Unix/Linux平台代码 | cpython | Modules/posixmodule.c |
| macOS平台代码 | cpython | Mac/ |
| 线程抽象 | cpython | Python/thread.c |
| **头文件层 Header Files Layer** | | |
| 公共API头文件 | cpython | Include/ |
| 内部头文件 | cpython | Include/internal/ |

---

## 按层次分类的详细清单

### 1. 应用层 (Application Layer)

| 组件 | 源文件 | 说明 |
|------|--------|------|
| python.c | Programs/python.c | 主程序入口 |
| _testembed.c | Programs/_testembed.c | 嵌入测试程序 |
| freeze_module.py | Programs/freeze_module.py | 冻结模块工具 |

### 2. 解释器核心层 (Interpreter Core Layer)

| 模块 | 目录/文件 | 功能 |
|------|----------|------|
| pythonrun.c | Python/pythonrun.c | Python运行时接口 |
| ceval.c | Python/ceval.c | 字节码求值循环 |
| compile.c | Python/compile.c | 字节码编译器 |
| ast.c | Python/ast.c | AST构建 |
| import.c | Python/import.c | 导入机制 |
| gc.c | Python/gc.c | 垃圾回收 |
| pylifecycle.c | Python/pylifecycle.c | 解释器生命周期 |
| symtable.c | Python/symtable.c | 符号表 |
| marshal.c | Python/marshal.c | 序列化 |
| frozen.c | Python/frozen.c | 冻结模块 |

### 3. 对象系统层 (Object System Layer)

| 模块 | 目录/文件 | 功能 |
|------|----------|------|
| object.c | Objects/object.c | 对象基类 |
| typeobject.c | Objects/typeobject.c | 类型系统 |
| dictobject.c | Objects/dictobject.c | 字典类型 |
| listobject.c | Objects/listobject.c | 列表类型 |
| unicodeobject.c | Objects/unicodeobject.c | 字符串类型 |
| longobject.c | Objects/longobject.c | 整数类型 |
| tupleobject.c | Objects/tupleobject.c | 元组类型 |
| setobject.c | Objects/setobject.c | 集合类型 |
| funcobject.c | Objects/funcobject.c | 函数对象 |
| methodobject.c | Objects/methodobject.c | 方法对象 |
| classobject.c | Objects/classobject.c | 类对象 |
| codeobject.c | Objects/codeobject.c | 代码对象 |
| genobject.c | Objects/genobject.c | 生成器对象 |
| coroobject.c | Objects/coroobject.c | 协程对象 |
| exceptions.c | Objects/exceptions.c | 异常对象 |

### 4. 解析器层 (Parser Layer)

| 模块 | 目录/文件 | 功能 |
|------|----------|------|
| pegen.c | Parser/pegen.c | PEG解析器核心 |
| parser.c | Parser/parser.c | 解析器接口 |
| lexer.c | Parser/lexer.c | 词法分析器 |
| token.c | Parser/token.c | 词法单元 |
| python.gram | Grammar/python.gram | Python语法定义 |
| Tokens | Grammar/Tokens | 词法单元定义 |
| asdl.py | Parser/asdl.py | ASDL处理 |
| asdl_c.py | Parser/asdl_c.py | ASDL C代码生成 |

### 5. C扩展模块层 (C Extension Layer)

| 模块 | 目录/文件 | 功能 |
|------|----------|------|
| _io/ | Modules/_io/ | I/O模块 |
| _json.c | Modules/_json.c | JSON编解码 |
| _ssl.c | Modules/_ssl.c | SSL/TLS支持 |
| _sqlite/ | Modules/_sqlite/ | SQLite数据库 |
| _sre/ | Modules/_sre/ | 正则表达式引擎 |
| _ctypes/ | Modules/_ctypes/ | 外部函数接口 |
| _asyncio.c | Modules/_asynciomodule.c | 异步IO |
| _threadmodule.c | Modules/_threadmodule.c | 线程模块 |
| _pickle.c | Modules/_pickle.c | 序列化 |
| _datetime.c | Modules/_datetime.c | 日期时间 |
| _hashopenssl.c | Modules/_hashopenssl.c | 哈希算法 |
| _bz2module.c | Modules/_bz2module.c | bz2压缩 |
| _lzma.c | Modules/_lzma.c | LZMA压缩 |
| zlibmodule.c | Modules/zlibmodule.c | zlib压缩 |
| _randommodule.c | Modules/_randommodule.c | 随机数 |
| _struct.c | Modules/_struct.c | 结构体打包 |
| _csv.c | Modules/_csv.c | CSV处理 |
| binascii.c | Modules/binascii.c | 二进制ASCII转换 |
| mathmodule.c | Modules/mathmodule.c | 数学函数 |
| timemodule.c | Modules/timemodule.c | 时间函数 |
| errnomodule.c | Modules/errnomodule.c | 错误码 |
| _suggestions.c | Modules/_suggestions.c | 建议系统 |

### 6. 平台抽象层 (Platform Abstraction Layer)

| 平台 | 目录 | 说明 |
|------|------|------|
| Windows | PC/ | Windows特定代码 |
| macOS | Mac/ | macOS特定代码 |
| Unix/Linux | Modules/posixmodule.c | POSIX接口 |
| 通用线程 | Python/thread.c | 线程抽象 |
| 通用文件 | Python/fileutils.c | 文件工具 |

### 7. 标准库层 (Standard Library Layer)

| 类别 | 目录 | 主要模块 |
|------|------|---------|
| 核心模块 | Lib/ | builtins, sys, io, os, types |
| 数据处理 | Lib/ | json, csv, re, pickle, struct, datetime |
| 网络通信 | Lib/ | socket, http, urllib, ssl, email |
| 文件系统 | Lib/ | pathlib, glob, shutil, tempfile |
| 并发编程 | Lib/ | threading, multiprocessing, asyncio, queue |
| 开发工具 | Lib/ | unittest, pdb, profile, logging |
| GUI | Lib/tkinter/, Lib/idlelib/ | tkinter, idlelib |
| 测试 | Lib/test/ | 测试套件 |

### 8. 头文件层 (Header Files Layer)

| 类别 | 目录 | 说明 |
|------|------|------|
| 公共API | Include/ | 公共C API头文件 |
| 内部API | Include/internal/ | 内部使用头文件 |
| Python.h | Include/Python.h | 主头文件 |
| pyconfig.h | PC/pyconfig.h (Windows) | 平台配置 |
| pyconfig.h.in | pyconfig.h.in (Unix) | 配置模板 |

---

## 参考资料

- [CPython源码结构](https://devguide.python.org/exploring/)
- [CPython目录结构说明](https://github.com/python/cpython#directory-structure)
