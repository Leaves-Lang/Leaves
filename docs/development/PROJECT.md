# Leaves 项目说明

## 1. 项目概况

| 项目         | 内容                                                         |
| ------------ | ------------------------------------------------------------ |
| 项目名称     | Leaves                                                       |
| 基础版本     | Lua 5.5.1                                                    |
| 当前版本     | 待确定                                                       |
| 实现语言     | ISO/IEC 9899:2024（C23）                                      |
| 主编译器     | LLVM Clang                                                   |
| 主要开发环境 | Windows + PowerShell                                         |
| 支持平台     | Windows、Linux、macOS                                        |
| 许可证       | MIT（见 `LICENSE`，Copyright (c) 2026 Leaves Lang）           |
| 参考源码     | `reference/lua-5.5.1/`（只读）                                |

Leaves 是一个轻量、可嵌入的独立脚本语言项目，从 Lua 5.5.1 派生。
它是一个独立的语言实现与生态，用 C23 现代化并重新组织 Lua 的实现，
同时保持 Lua 5.5.1 的脚本语法与可观察语义。

Leaves 不是 C++ 项目，也不打算成为 Lua C API 或 Lua 二进制 ABI 的
drop-in 替代品。

## 2. 项目目标

以下目标来自 `AGENTS.md`：

- 用 C23 现代化实现。
- 保持 Lua 的简洁性。
- 保持 Lua 的语言语法。
- 保持 Lua 的脚本运行语义。
- 建立独立的 C API。
- 建立独立的字节码标识。
- 提高可维护性与类型安全。
- 减少不必要的遗留兼容代码。
- 保持或提升执行性能。
- 支持 Windows、Linux、macOS。
- 保持实现轻量。
- 避免不必要的依赖。

## 3. 非目标

- 不使用 C++ 实现核心。
- 不承诺与 Lua C API 的源码兼容。
- 不承诺与 Lua 的二进制 ABI 兼容。
- 不引入新关键字、新运算符、新语法、静态类型或新的语言级对象模型
  （除非用户明确要求）。

## 4. 技术栈

- 语言标准：C23。
- 主编译器：LLVM Clang；MSVC 作为 Windows 上的可用工具链。
- 构建：CMake + Ninja + CTest + CMake Presets。
- 主要开发环境：Windows 11、PowerShell、Windows SDK、UCRT。
- 版本控制：Git。

当前机器的工具链实测情况见 `docs/development/PLATFORM.md` 与
`docs/progress/KNOWN_ISSUES.md`（Clang 尚未安装，CMake/Ninja 位于
Visual Studio 安装目录内但不在 PATH 中）。

## 5. 已确认的设计决策

以下决策已经由用户确认，不得擅自更改：

| 编号 | 决策                                           | 状态   |
| ---- | ---------------------------------------------- | ------ |
| D-01 | 项目名称为 Leaves                             | 已确认 |
| D-02 | 基于 Lua 5.5.1                                 | 已确认 |
| D-03 | 使用 C23                                      | 已确认 |
| D-04 | 主编译器为 LLVM Clang                         | 已确认 |
| D-05 | Windows 是主要开发环境                        | 已确认 |
| D-06 | 同时支持 Windows、Linux、macOS                 | 已确认 |
| D-07 | 保持 Lua 原始源码风格                         | 已确认 |
| D-08 | 保持 Lua 5.5.1 脚本语法                       | 已确认 |
| D-09 | 保持 Lua 脚本运行语义                         | 已确认 |
| D-10 | 使用独立 C API                                | 已确认 |
| D-11 | 使用独立字节码标识和版本体系                  | 已确认 |
| D-12 | 公开 C API 前缀为 `lv_`                        | 已确认 |
| D-13 | 辅助库前缀为 `lvL_`                            | 已确认 |
| D-14 | 内部函数保留 Lua 子系统缩写风格                | 已确认 |
| D-15 | 脚本文件后缀为 `.leaf`                         | 已确认 |
| D-16 | 字节码文件后缀为 `.leafc`                      | 已确认 |
| D-17 | 源码注释使用英文                              | 已确认 |
| D-18 | 项目文档使用中文                              | 已确认 |

## 6. 待定事项（提议，尚未批准）

以下内容只是提议，不得视为已经批准：

- 公共头文件的最终集合（当前骨架中没有 `leaves.hpp`，但迁移映射提到了它）。
- 字节码魔数、版本字段、格式字段的具体取值。
- 内部类型命名（例如 `lua_State` 是否改名为 `lv_State`）。
- 版本宏方案（`LUA_VERSION` 系列如何改名）。
- 默认模块搜索路径与 `.leafc` 在路径中的写法。
- `leaves` / `leavesc` 的命令行选项。
- 是否保留 `LUA_COMPAT_*` 兼容层。
- 标准库是否为每个库建立头文件（需避免 `math.h`、`string.h`、`io.h`、
  `os.h`、`table.h` 等与标准头重名）。
- 平台专用代码与 `package` 库之间的所有权划分。

## 7. 目录结构（当前）

```text
Leaves/
├── .opencode/skills/        OpenCode 技能
├── .github/workflows/       CI 工作流（空）
├── cmake/                   CMake 辅助模块（空文件）
├── include/leaves/          公共头文件（空文件）
├── src/
│   ├── api/                 C API 与辅助库
│   ├── core/                运行时对象、状态、字符串、表、元方法
│   ├── compiler/            词法、语法、代码生成、字节码
│   ├── memory/              分配器与 GC
│   ├── platform/            windows/、posix/、macos/
│   ├── stdlib/              标准库
│   └── vm/                  虚拟机、执行、调试
├── tools/leaves/            解释器
├── tools/leavesc/           字节码编译器
├── tests/                   api、bytecode、compiler、differential、
│                            language、memory、platform、regression、
│                            stdlib、vm
├── benchmarks/              arithmetic、calls、gc、loops、strings、tables
├── examples/                embedding、modules、hello.leaf、fibonacci.leaf
├── scripts/                 build.ps1、test.ps1、benchmark.ps1
├── docs/                    development、architecture、migration、progress、…
├── reference/lua-5.5.1/     上游参考源码（只读）
├── AGENTS.md
├── CMakeLists.txt
├── CMakePresets.json
└── LICENSE、NOTICE、README.md、CHANGELOG.md、ROADMAP.md
```

## 8. 文档索引

- 开发规范：`docs/development/`
- 架构说明：`docs/architecture/`
- 迁移资料：`docs/migration/`
- 进度记录：`docs/progress/`
