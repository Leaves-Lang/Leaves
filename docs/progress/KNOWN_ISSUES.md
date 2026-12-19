# Leaves 已知问题

## 问题列表

| ID        | 描述                                   | 严重程度 | 状态   |
| --------- | -------------------------------------- | -------- | ------ |
| ISSUE-001 | Windows 环境缺少 LLVM Clang 编译器     | 高       | 未解决 |
| ISSUE-002 | CMake/Ninja 不在 PATH 中               | 中       | 未解决 |
| ISSUE-003 | 无 GNU Make，参考 Makefile 无法直接使用 | 中       | 未解决 |
| ISSUE-004 | `include/leaves/leaves.hpp` 不在目录骨架中 | 低   | 未解决 |
| ISSUE-005 | `loadlib.c` 平台代码归属未决           | 中       | 未解决 |
| ISSUE-006 | `lzio` 映射可能引入跨子系统依赖        | 中       | 未解决 |
| ISSUE-007 | `llimits.h` 被标准库与工具包含         | 中       | 未解决 |
| ISSUE-008 | 尚无测试套件                           | 高       | 未解决 |
| ISSUE-009 | 两份 `FILE_MAPPING` 占位文档重复       | 低       | 未解决 |
| ISSUE-010 | Linux/macOS 当前不可验证               | 中       | 未解决 |
| ISSUE-011 | 上游 Lua 版权声明未落入 `LICENSE`      | 中       | 未解决 |
| ISSUE-012 | `README.md` 为空且与 Git 记录不一致    | 低       | 已解决 |
| ISSUE-013 | `.vscode/settings.json` 不是合法 JSON  | 中       | 未解决 |
| ISSUE-014 | `.clang-tidy` 含当前版本不识别的条目   | 中       | 未解决 |
| ISSUE-015 | `cmake/*.cmake` 为空且未被引用         | 低       | 未解决 |
| ISSUE-016 | 行宽规范冲突（79 vs 80）               | 低       | 未解决 |
| ISSUE-017 | 版本标识四处不一致                     | 低       | 未解决 |
| ISSUE-018 | MSVC 的 C23 支持不完整                 | 中       | 未解决 |
| ISSUE-019 | `clang-tidy --verify-config` 退出码不可靠 | 低   | 未解决 |
| ISSUE-020 | 部分文档滞后于工程状态                 | 低       | 部分解决 |
| ISSUE-021 | `docs/decisions/` 缺失，决策记录位置不一致 | 低  | 未解决 |
| ISSUE-022 | 启用 benchmarks/examples 选项会导致配置失败 | 低 | 未解决 |

## 问题详情

### ISSUE-001

状态：未解决
严重程度：高
影响平台：Windows（当前开发环境）
影响模块：全部（构建）

问题描述：主编译器 LLVM Clang 未安装；PATH 与常见安装位置
（`C:\Program Files\LLVM` 等）均未找到 `clang.exe`。
Visual Studio 的 LLVM 目录只有 `clang-format`、`clang-tidy`。
`CMakePresets.json` 的 `clang` 基座预设设置 `CMAKE_C_COMPILER=clang`，
因此所有 Windows 预设都无法完成配置。

复现条件：`Get-Command clang`；或 `cmake --preset windows-bootstrap`。

预期行为：Clang 可用，可以编译 C23 代码。

实际行为：命令不存在；CMake 报
`The CMAKE_C_COMPILER: clang is not a full path and was not found in the PATH.`

参考 Lua 行为：与 Lua 无关，属于 Leaves 工具链问题。

已完成调查：检查了 PATH、`C:\Program Files`、Visual Studio LLVM 目录；
实际执行了 CMake 预设配置（失败）。

建议解决方案：安装 LLVM/Clang（Windows 发行版），加入 PATH，
或把预设中的编译器改为绝对路径（需要架构决策）。

验证要求：`clang --version` 成功；参考构建与 Leaves 构建可在 Windows 上执行。

### ISSUE-002

状态：未解决
严重程度：中
影响平台：Windows
影响模块：构建

问题描述：CMake 4.3.1 与 Ninja 1.13.2 存在于 Visual Studio 安装目录，
但不在 PATH 中。

复现条件：`Get-Command cmake`、`Get-Command ninja`；
`cmake --preset windows-bootstrap`（报找不到 Ninja）。

预期行为：构建工具可直接调用。

实际行为：命令不存在于 PATH；只能通过绝对路径调用。
指定 `-DCMAKE_MAKE_PROGRAM=<ninja>` 后才会继续到 Clang 检查。

已完成调查：定位到
`D:\VisualStudio\2026\Common7\IDE\CommonExtensions\Microsoft\CMake\...`。

建议解决方案：在开发脚本（`scripts/build.ps1`）中检测并注入路径，
或由用户在环境中配置 PATH。不得硬编码到项目代码中。

验证要求：`cmake --version`、`ninja --version` 在新 shell 中可用。

### ISSUE-003

状态：未解决
严重程度：中
影响平台：Windows
影响模块：参考构建

问题描述：没有 GNU Make，参考实现的 Makefile 无法直接运行。

复现条件：`Get-Command make`。

预期行为：可执行 `make` 或等效构建。

实际行为：命令不存在。

已完成调查：确认无 mingw/msys/chocolatey。

建议解决方案：不修改参考源码；使用 CMake 工程或直接以 MSVC/Clang
命令构建参考实现（隔离构建目录）。

验证要求：参考构建成功且不污染参考树。

### ISSUE-004

状态：未解决
严重程度：低
影响模块：公共头文件、迁移映射

问题描述：映射表包含 `lua.hpp → include/leaves/leaves.hpp`，
但当前目录骨架中没有该文件。

已完成调查：目录骨架只有 5 个 `.h` 头文件。

建议解决方案：决定是否支持 C++ 头文件；若不支持，更新映射表并记录原因；
若支持，补充文件。

验证要求：映射表与目录结构一致。

### ISSUE-005

状态：未解决
严重程度：中
影响模块：Platform、Stdlib

问题描述：`loadlib.c` 映射到 `src/stdlib/package.c`，
但它包含平台动态加载（`dlopen`/`LoadLibrary`）代码，
与 `src/platform/` 的职责重叠。

建议解决方案：在 Phase 04 之前形成架构决策：
平台加载实现放在 `src/platform/`，`package.c` 只调用抽象接口；
或者明确记录 `package.c` 拥有该职责。

验证要求：决策记录在唯一决策位置，并反映到依赖文档。

### ISSUE-006

状态：未解决
严重程度：中
影响模块：API、VM、Compiler

问题描述：`lzio.c/h` 映射到 `src/compiler/stream.*`，
但 `lapi.c`、`ldo.c`、`llex.c`、`lundump.c`、`lua.c` 都依赖它，
可能形成 API/VM → Compiler 的依赖边。

建议解决方案：评估是否将流模块放在更低层（如 `src/core/` 或独立目录），
或明确接受该依赖并记录。

验证要求：CMake 目标依赖图无未记录的循环。

### ISSUE-007

状态：未解决
严重程度：中
影响模块：Stdlib、Tools

问题描述：全部 11 个标准库文件与工具（`lua.c`、`luac.c`）
都直接包含内部头 `llimits.h`，与“标准库只依赖公开 API”的理想规则冲突。

建议解决方案：迁移时保留并记录该依赖（最小改动），
或在后续阶段提供公开的等价设施并逐步消除。

验证要求：依赖文档与实际 include 一致。

### ISSUE-008

状态：未解决
严重程度：高
影响模块：测试

问题描述：当前没有可运行的测试套件：

- `tests/` 只有 10 个空目录，测试文件数为 0。
- `tests/CMakeLists.txt` 不存在，已注册 CTest 测试数为 0。
- 没有参考 Lua 可执行文件，也没有 Leaves 可执行文件。
- `scripts/test.ps1` 为 0 字节占位。
- Lua 官方测试集未随参考源码提供。

建议解决方案：Phase 03 建立 CTest、冒烟测试、语言回归、差分测试与
C API 测试；官方测试集需用户批准后获取。

验证要求：`ctest` 可运行并输出真实结果。

### ISSUE-009

状态：未解决
严重程度：低
影响模块：文档

问题描述：`docs/development/FILE_MAPPING.md`（早期占位，空文件）与
`docs/migration/FILE_MAPPING.md`（正式映射）重复；
技能参考中还有第三份 `file-mapping.md`。

建议解决方案：保留 `docs/migration/FILE_MAPPING.md` 作为唯一来源，
将开发文档中的占位文件改为指针或删除（需要用户确认）。

验证要求：不存在两份内容冲突的映射文档。

### ISSUE-010

状态：未解决
严重程度：中
影响平台：Linux、macOS
影响模块：平台验证

问题描述：当前只有 Windows 环境，Linux/macOS 构建与测试无法执行。

建议解决方案：在 CI（`.github/workflows/`，当前为空）或可用机器上验证；
在此之前一律标记为“未执行”。

验证要求：有实际的 Linux/macOS 构建与测试记录后才能标记通过。

### ISSUE-011

状态：未解决
严重程度：中
影响模块：许可证、发布

问题描述：参考源码来自 Lua（MIT，Lua.org/PUC-Rio）：

- `reference/lua-5.5.1/src/lua.h` 第 16 行与第 523-544 行包含 Lua 的版权与 MIT 许可声明。
- 根目录 `LICENSE` 只包含 Leaves 的 MIT 声明（第 3 行：`Copyright (c) 2026 Leaves Lang`）。
- `NOTICE`（103 行）记录上游信息，但第 86-87 行声称相关版权与许可声明
  “已包含在随项目分发的 LICENSE 文件中”，与实际不符。

影响：MIT 许可要求在所有副本中保留版权声明；文档之间存在矛盾。

建议解决方案：在 `LICENSE` 或明确的第三方许可文件中补齐 Lua 的版权行与
MIT 文本，并修正 `NOTICE` 的表述；不要删除任何现有声明。

验证要求：许可证检查（发布前）通过，`NOTICE` 与 `LICENSE` 内容一致。

### ISSUE-012

状态：已解决（2026-12-19）
严重程度：低
影响模块：文档

问题描述（历史）：`README.md` 曾为空文件，与 Git 记录不一致。

当前情况：`README.md` 已存在且有实际内容（1410 行），其中明确说明
版本为开发标识、功能“不代表所有功能均已实现或通过验证”，未发现虚假完成声明。

剩余事项：版本标识与其他文档不一致，见 ISSUE-017。

### ISSUE-013

状态：未解决
严重程度：中
影响平台：Windows（开发环境）
影响模块：编辑器配置

问题描述：`.vscode/settings.json` 不是合法 JSON：
第 75 行 `clangd.arguments` 数组以 `]` 结束后缺少逗号，
第 76 行直接开始下一个键；第 68 行缩进也不规范。

复现条件：用任意 JSON 解析器读取该文件。

预期行为：VS Code 正常加载全部设置。

实际行为：解析失败，文件中的编码、格式化、clangd 等设置可能全部不生效。

建议解决方案：在 `]` 后补逗号并修正缩进。

验证要求：JSON 解析成功；VS Code 中无解析错误。

### ISSUE-014

状态：未解决
严重程度：中
影响模块：静态分析

问题描述：`.clang-tidy` 含当前 LLVM 22 不识别的条目：

- 第 41 行：`AnalyzeTemporaryDtors`
- 第 16 行：检查项 `bugprone-copy-paste-errors`
- 第 52 行：选项 `readability-redundant-control-flow.CheckEndOfFunctionReturn`

实际执行 `clang-tidy --verify-config` 时 stdout 报告
“No config errors detected.”，stderr 却输出上述解析错误。

建议解决方案：删除或更正这些条目（先用 `--list-checks` 确认现有检查名）。

验证要求：`--verify-config` 的 stdout 与 stderr 均无错误。

### ISSUE-015

状态：未解决
严重程度：低
影响模块：构建

问题描述：`cmake/Compiler.cmake`、`Features.cmake`、`Options.cmake`、
`Platform.cmake`、`Sanitizers.cmake`、`Warnings.cmake` 均为 0 字节，
且顶层 `CMakeLists.txt` 没有 `include()` 它们；对应逻辑全部内联在
顶层文件中。

建议解决方案：二选一：把逻辑拆入模块并 `include()`，或删除空文件。

验证要求：目录结构与实际构建逻辑一致。

### ISSUE-016

状态：未解决
严重程度：低
影响模块：代码风格

问题描述：行宽规范不一致：

- `docs/development/CODE_STYLE.md`：最大 79 列。
- `.clang-format`：`ColumnLimit: 80`。
- `.editorconfig`：`max_line_length = 80`（部分段落为 100）。

参考源码实测最长行 79 列。

建议解决方案：确认参考 Lua 风格实际上限后统一（建议 79），
或在文档中说明“正文 79、工具 80”的理由。

验证要求：三处规范一致。

### ISSUE-017

状态：未解决
严重程度：低
影响模块：版本管理、文档

问题描述：版本标识不一致：

- `CMakeLists.txt`：`VERSION 0.1.0`
- `README.md`：`0.1.0-dev`
- `docs/progress/STATUS.md`、`docs/development/PROJECT.md`：待确定

建议解决方案：确定一个版本字符串并在全部位置统一。

验证要求：四处一致。

### ISSUE-018

状态：未解决
严重程度：中
影响平台：Windows
影响模块：构建、C23 迁移

问题描述：本机唯一可用的 C 编译器 MSVC 19.51（`/std:clatest`，
`__STDC_VERSION__ = 202312L`）不支持 C23 关键字
`bool`/`true`/`false`、`nullptr`、`constexpr`（实测编译失败），
因此无法通过 `CMakeLists.txt` 的 C23 基线检查。
Clang 未安装，无法验证主编译器。

建议解决方案：不要把 MSVC 当作 C23 基线的替代编译器；
安装 Clang，或明确调整 C23 策略与回退方案（需要架构决策）。

验证要求：目标编译器上实际编译通过，并记录探测结果
（见 `docs/development/C23_FEATURES.md`）。

### ISSUE-019

状态：未解决
严重程度：低
影响模块：CI、静态分析

问题描述：`clang-tidy --verify-config` 在配置解析出错时仍返回退出码 0
（错误只出现在 stderr）。CI 若只看退出码会漏掉配置错误。

建议解决方案：CI 检查 stderr 输出或显式解析配置。

验证要求：配置错误时 CI 能失败。

### ISSUE-020

状态：部分解决
严重程度：低
影响模块：文档

问题描述：部分文档滞后于实际工程文件：

- `docs/architecture/OVERVIEW.md` 仍称 CMake 未建立。
- 其他已同步项（STATUS/TASKS/KNOWN_ISSUES）在 2026-12-19 更新。

建议解决方案：在允许的范围内同步其余文档。

验证要求：文档不再与仓库状态矛盾。

### ISSUE-021

状态：未解决
严重程度：低
影响模块：文档、决策管理

问题描述：`AGENTS.md` 与 `ROADMAP.md` 引用 `docs/decisions/`，
但该目录不存在；`docs/progress/DECISIONS.md` 存在且为空。
决策记录没有唯一落点。

建议解决方案：建立 `docs/decisions/`（ADR 编号）或把
`docs/progress/DECISIONS.md` 定为唯一来源，并统一所有引用。

验证要求：所有引用指向实际存在的位置。

### ISSUE-022

状态：未解决
严重程度：低
影响模块：构建

问题描述：`LEAVES_BUILD_BENCHMARKS` / `LEAVES_BUILD_EXAMPLES` 启用时
直接 `add_subdirectory(benchmarks/examples)`，但这两个目录没有
`CMakeLists.txt`，配置会失败；`tests` 分支则有 `EXISTS` 保护。

建议解决方案：仿照 `tests` 增加存在性检查并给出明确提示，
或在文档中声明选项暂不可用。

验证要求：开启选项时给出清晰错误或正常工作。
