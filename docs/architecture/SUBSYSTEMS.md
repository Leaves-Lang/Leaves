# Leaves 子系统划分

## 1. 总览

| 子系统   | 职责                                         | Lua 文件数 | 目标目录         | 迁移状态   |
| -------- | -------------------------------------------- | ---------- | ---------------- | ---------- |
| API      | 公共 C API、辅助库                           | 3          | `src/api/`       | 未开始     |
| Core     | 对象、状态、字符串、表、函数、元方法、基础类型 | 16         | `src/core/`      | 未开始     |
| Memory   | 分配器、垃圾回收                             | 4          | `src/memory/`    | 未开始     |
| Compiler | 词法、语法、代码生成、指令、字节码           | 14         | `src/compiler/`  | 未开始     |
| VM       | 执行、调用栈、错误处理、调试                 | 7          | `src/vm/`        | 未开始     |
| Stdlib   | 标准库                                       | 11         | `src/stdlib/`    | 未开始     |
| Platform | 操作系统集成、动态加载、控制台               | （横切）   | `src/platform/`  | 未开始     |
| Tools    | 解释器、编译器                               | 2          | `tools/`         | 未开始     |

参考源码共 62 个源文件（34 个 `.c`、27 个 `.h`、1 个 `.hpp`），
全部已在 `docs/migration/FILE_MAPPING.md` 中映射。

## 2. API 子系统

职责：公共 C API、栈访问、值转换、函数调用、嵌入接口。

| Lua 文件   | 目标文件              | 职责                                   |
| ---------- | --------------------- | -------------------------------------- |
| `lapi.c`   | `src/api/api.c`       | 公共 API 实现：栈操作、表访问、调用、加载 |
| `lapi.h`   | `src/api/api.h`       | 内部辅助接口（`lua_` 函数声明）         |
| `lauxlib.c`| `src/api/auxiliary.c` | 辅助库：参数检查、缓冲区、模块注册     |

辅助库的公共头为 `lauxlib.h` → `include/leaves/leavesaux.h`。

## 3. Core 子系统

职责：运行时对象表示、状态表示、字符串、表、函数、闭包、元方法。

| Lua 文件     | 目标文件                   | 职责                                         |
| ------------ | -------------------------- | -------------------------------------------- |
| `lobject.c/h`| `src/core/object.c/h`      | 对象操作、数值/字符串转换、格式化             |
| `lstate.c/h` | `src/core/state.c/h`       | `lua_State`/`global_State` 生命周期、线程、栈、CallInfo |
| `lfunc.c/h`  | `src/core/function.c/h`    | 闭包、upvalue、函数原型管理                   |
| `lstring.c/h`| `src/core/lv_string.c/h`   | 字符串驻留、短/长字符串                      |
| `ltable.c/h` | `src/core/table.c/h`       | 表实现（数组部分 + 哈希部分）                 |
| `ltm.c/h`    | `src/core/metamethod.c/h`  | 元方法名、快速 tag-method 缓存                |
| `llimits.h`  | `src/core/lv_limits.h`     | 基础类型、限制、cast、断言、`LUAI_FUNC`       |
| `lprefix.h`  | `src/core/prefix.h`        | 平台 feature-test 宏（必须先于任何头文件）    |
| `lctype.c/h` | `src/core/charclass.c/h`   | ASCII 字符分类（独立于 `ctype.h`）            |

## 4. Memory 子系统

职责：运行时分配、重分配、内存核算、垃圾回收、对象遍历、终结。

| Lua 文件   | 目标文件                 | 职责                                     |
| ---------- | ------------------------ | ---------------------------------------- |
| `lmem.c/h` | `src/memory/allocator.c/h`| 分配器封装、尺寸溢出检查、内存错误       |
| `lgc.c/h`  | `src/memory/gc.c/h`      | 增量/分代 GC、屏障、弱表、终结器、对象年龄 |

## 5. Compiler 子系统

职责：源输入、词法、语法、代码生成、指令定义、字节码序列化。

| Lua 文件      | 目标文件                 | 职责                                   |
| ------------- | ------------------------ | -------------------------------------- |
| `llex.c/h`    | `src/compiler/lexer.c/h`  | 词法分析                               |
| `lparser.c/h` | `src/compiler/parser.c/h` | 语法分析与代码生成驱动                 |
| `lcode.c/h`   | `src/compiler/codegen.c/h`| 寄存器分配、常量、跳转、指令发射       |
| `lopcodes.c/h`| `src/compiler/opcode.c/h` | 指令格式、操作数编码、opmode 表        |
| `lopnames.h`  | `src/compiler/opnames.h`  | 指令助记符名称                         |
| `ldump.c`     | `src/compiler/dump.c`     | 字节码序列化                           |
| `lundump.c/h` | `src/compiler/undump.c/h` | 字节码反序列化与校验                   |
| `lzio.c/h`    | `src/compiler/stream.c/h` | 缓冲输入流                             |

## 6. VM 子系统

职责：指令执行、函数执行、调用帧、栈管理、运行时错误传播、调试支持。

| Lua 文件       | 目标文件                  | 职责                                 |
| -------------- | ------------------------- | ------------------------------------ |
| `lvm.c/h`      | `src/vm/vm.c/h`           | 执行循环、算术、比较、索引           |
| `ldo.c/h`      | `src/vm/execution.c/h`    | 调用/返回、栈增长、错误处理、协程     |
| `ldebug.c/h`   | `src/vm/debug.c/h`        | 调试钩子、traceback、错误位置        |
| `ljumptab.h`   | `src/vm/jumptable.h`      | 指令分派跳转表                       |

## 7. Stdlib 子系统

职责：脚本可见的库、标准函数、模块加载、辅助功能。

| Lua 文件     | 目标文件                    | 职责                     |
| ------------ | --------------------------- | ------------------------ |
| `lbaselib.c` | `src/stdlib/base.c`         | 基础库                   |
| `lcorolib.c` | `src/stdlib/coroutine.c`    | 协程库                   |
| `ldblib.c`   | `src/stdlib/debuglib.c`     | 调试库                   |
| `liolib.c`   | `src/stdlib/io.c`           | I/O 库                   |
| `lmathlib.c` | `src/stdlib/mathlib.c`      | 数学库                   |
| `loadlib.c`  | `src/stdlib/package.c`      | `package`/`require`、动态加载 |
| `loslib.c`   | `src/stdlib/os.c`           | 操作系统库               |
| `lstrlib.c`  | `src/stdlib/stringlib.c`    | 字符串库                 |
| `ltablib.c`  | `src/stdlib/tablelib.c`     | 表库                     |
| `lutf8lib.c` | `src/stdlib/utf8.c`         | UTF-8 库                 |
| `linit.c`    | `src/stdlib/init.c`         | 标准库注册               |

`loadlib.c` 包含平台相关的动态加载代码，其与 `src/platform/` 的
所有权边界需要决策。

## 8. Platform 子系统

职责：操作系统集成、原生动态库加载、控制台、平台相关文件系统行为。

参考实现中的平台相关代码分布在
`lprefix.h`、`luaconf.h`、`loadlib.c`、`loslib.c`、`liolib.c`、`lua.c`。
迁移时需要把这些横切部分集中到 `src/platform/{windows,posix,macos}/`，
同时保持语言语义不落入平台层。

## 9. Tools

| Lua 文件 | 目标文件               | 职责                         |
| -------- | ---------------------- | ---------------------------- |
| `lua.c`  | `tools/leaves/main.c`  | 独立解释器（REPL、命令行）    |
| `luac.c` | `tools/leavesc/main.c` | 独立字节码编译器             |

`luac.c` 直接依赖内部模块（`lapi.h`、`lobject.h`、`lopcodes.h`、
`lopnames.h`、`lstate.h`、`lundump.h`、`ldebug.h`），
而 `lua.c` 主要使用公开接口加 `llimits.h`。这一差异必须保留在依赖规则中。
