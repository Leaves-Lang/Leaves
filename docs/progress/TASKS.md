# Leaves 开发任务

## 状态说明

- TODO：未开始
- DOING：进行中
- IMPLEMENTED：已经实现，尚未完整验证
- DONE：完成并验证
- BLOCKED：存在阻塞
- DEFERRED：暂时延期

## 当前任务

| ID       | 任务               | 优先级 | 状态        | 依赖              |
| -------- | ------------------ | ------ | ----------- | ----------------- |
| TASK-001 | 建立参考源码       | P0     | DONE        | 无                |
| TASK-002 | 建立参考构建       | P0     | BLOCKED     | TASK-001、TASK-006 |
| TASK-003 | 项目文档初始化     | P1     | IMPLEMENTED | 无                |
| TASK-004 | Lua 5.5.1 源码分析 | P1     | DONE        | TASK-001          |
| TASK-005 | 文件迁移映射核对   | P1     | DONE        | TASK-001          |
| TASK-006 | 工具链准备         | P0     | TODO        | 无                |
| TASK-007 | CMake 工程骨架     | P0     | IMPLEMENTED | TASK-006          |
| TASK-008 | 测试基础设施       | P0     | TODO        | TASK-007          |
| TASK-009 | 源文件重定位       | P1     | TODO        | TASK-007          |
| TASK-010 | 符号重命名         | P1     | TODO        | TASK-009          |
| TASK-011 | C23 现代化         | P2     | TODO        | TASK-010          |
| TASK-012 | 平台验证           | P2     | DEFERRED    | TASK-011          |
| TASK-013 | 性能基准           | P3     | DEFERRED    | TASK-012          |
| TASK-014 | 修复 VS Code 配置 JSON | P1 | TODO        | 无                |
| TASK-015 | 补全上游版权声明   | P1     | TODO        | 无                |
| TASK-016 | 清理 `.clang-tidy`  | P2     | TODO        | 无                |
| TASK-017 | 处理空 CMake 模块  | P2     | TODO        | 无                |
| TASK-018 | 合并重复映射文档   | P3     | TODO        | 无                |
| TASK-019 | 统一行宽规范       | P3     | TODO        | 无                |
| TASK-020 | 统一版本标识       | P3     | TODO        | 无                |
| TASK-021 | `leaves.hpp` 决策  | P3     | TODO        | 无                |
| TASK-022 | 统一决策记录位置   | P3     | TODO        | 无                |
| TASK-023 | 同步滞后文档       | P2     | IMPLEMENTED | 无                |

## 任务详情

### TASK-001 建立参考源码

目标：

- 建立未经修改的 Lua 5.5.1 参考源码。

验收条件：

- 确认源码实际版本。
- 确认源码完整性。
- 保留原始许可证。
- 不修改原始参考源码。

验证记录：

- 已确认：`reference/lua-5.5.1/src/lua.h` 中 `LUA_VERSION_NUM = 505`、
  `LUA_RELEASE = "5.5.1"`。
- 已确认：`src/`、`doc/`、`Makefile`、`README` 均存在。
- 已确认：license 声明保留在源码文件中，根目录 `LICENSE` 为 MIT。
- 未对参考源码做任何修改（只读检查）。

### TASK-002 建立参考构建

目标：

- 在隔离构建目录中构建参考 Lua 5.5.1，记录编译器配置与基线行为。

验收条件：

- 构建成功，`lua -v` 输出 5.5.1。
- 冒烟脚本运行成功。
- 记录编译器、版本、编译选项与执行命令。
- 构建产物不在参考树内。

验证记录：

- 未执行。阻塞原因：当前环境没有 Clang，也没有 GNU Make。
- 2026-12-19：`cmake --preset windows-bootstrap` 实际执行失败：
  先是 Ninja 不在 PATH，指定 Ninja 绝对路径后 Clang 仍不可用。
  详见 `docs/development/BUILD.md`。

### TASK-003 项目文档初始化

目标：

- 建立开发规范、架构说明、迁移资料与进度文档。

验收条件：

- 用户指定的文档存在且有实际内容。
- 已确认决策与提议严格区分。
- 不包含未经验证的构建/测试结论。

验证记录：

- 文档已写入（IMPLEMENTED），等待用户审阅。

### TASK-004 Lua 5.5.1 源码分析

目标：

- 基于实际源码分析文件职责、模块依赖、公开 API、内部前缀、
  核心数据结构、构建系统、平台代码与 C 兼容层。

验收条件：

- 结论可以追溯到实际文件与行。
- 不根据旧版本 Lua 猜测。

验证记录：

- 已完成，结果见 `docs/architecture/` 下的各文档。

### TASK-005 文件迁移映射核对

目标：

- 核对技能中的文件迁移映射是否完整。

验收条件：

- 与 `reference/lua-5.5.1/src/` 的实际文件清单程序化比对。

验证记录：

- 已完成：映射 62 项，实际 62 项，无差异。
- 发现的问题见 `docs/migration/FILE_MAPPING.md` 第 10 节。

### TASK-006 工具链准备

目标：

- 安装或定位 LLVM Clang。
- 使 CMake 与 Ninja 可调用（PATH 或记录绝对路径）。

验收条件：

- `clang --version`、`cmake --version`、`ninja --version` 可用。
- 版本记录到 `docs/development/PLATFORM.md`。

验证记录：

- 未执行。
- 2026-12-19 调查：CMake 4.3.1、CTest、Ninja 1.13.2 位于 VS 安装目录
  （不在 PATH）；Clang 编译器未安装；MSVC 19.51 可用。
  工具链尚未准备完成，详见 `docs/development/TOOLCHAIN.md`。

### TASK-007 CMake 工程骨架

目标：

- 建立顶层 `CMakeLists.txt`、`cmake/*.cmake` 模块与 Presets。

验收条件：

- `cmake -B build` 配置成功。
- `cmake --build build` 可构建（初始目标可以为空库/占位工具）。
- `ctest` 可运行。
- Windows 上配置成功并记录编译器。

验证记录：

- 2026-12-19：`CMakeLists.txt`（951 行）与 `CMakePresets.json`（394 行）
  已存在；`cmake --list-presets=all` 成功；`cmake --preset windows-bootstrap`
  失败（阻塞于 TASK-006）。状态为 IMPLEMENTED，尚未验证。

### TASK-008 测试基础设施

目标：

- 建立 CTest、冒烟测试、语言回归、差分测试与 C API 测试框架。

验收条件：

- `ctest` 可运行并报告结果。
- 差分测试可以对比参考 Lua 与 Leaves。

验证记录：

- 未执行（依赖 TASK-002、TASK-007）。

### TASK-009 源文件重定位

目标：

- 按 `docs/migration/FILE_MAPPING.md` 将源文件迁移到目标目录。

验收条件：

- 行为不变，构建通过，docs 更新。

验证记录：

- 未执行。

### TASK-010 符号重命名

目标：

- 按 `docs/migration/SYMBOL_MAPPING.md` 执行已批准的符号映射。

验收条件：

- 无未批准的重命名；构建与测试通过。

验证记录：

- 未执行。

### TASK-011 C23 现代化

目标：

- 逐子系统应用 C23 政策。

验收条件：

- 每个子系统独立完成，保持可构建、可测试。

验证记录：

- 未执行。

### TASK-012 平台验证

目标：

- Windows、Linux、macOS 构建与平台特性验证。

验收记录：

- DEFERRED：Linux/macOS 环境当前不可用。

### TASK-013 性能基准

目标：

- 建立基准集并记录测量数据。

验证记录：

- DEFERRED：依赖可运行的实现。

### TASK-014 修复 VS Code 配置 JSON

目标：

- 修复 `.vscode/settings.json` 的语法错误。

验收条件：

- 文件可被 JSON 解析器解析。
- clangd、编码、格式化等设置实际生效。

验证记录：

- 静态确认：第 75 行数组结束后缺少逗号（第 76 行紧跟下一个键）；
  第 68 行缩进不规范。
- 未在 VS Code 中打开验证。

### TASK-015 补全上游版权声明

目标：

- 使 `LICENSE`/`NOTICE` 满足上游 MIT 许可的保留要求。

验收条件：

- `LICENSE` 或明确的第三方许可文件包含 Lua 5.5.1 的版权与许可声明。
- `NOTICE` 不再声称 `LICENSE` 已包含实际不存在的内容。

验证记录：

- 未执行。
- `LICENSE` 第 3 行只有 `Copyright (c) 2026 Leaves Lang`。
- `NOTICE` 第 86-87 行与实际不符。

### TASK-016 清理 `.clang-tidy`

目标：

- 移除或更正 LLVM 22 不识别的配置条目。

验收条件：

- `clang-tidy --verify-config` 的 stdout 与 stderr 均无错误。

验证记录：

- 未执行。
- 第 41 行 `AnalyzeTemporaryDtors`；第 16 行 `bugprone-copy-paste-errors`；
  第 52 行 `readability-redundant-control-flow.CheckEndOfFunctionReturn`。

### TASK-017 处理空 CMake 模块

目标：

- 决定 `cmake/*.cmake` 六個空文件的去留：接入顶层配置或删除。

验收条件：

- 目录结构与实际构建逻辑一致，无空占位被误认为已实现。

验证记录：

- 未执行。六个文件均为 0 字节，且 `CMakeLists.txt` 未 `include()` 它们。

### TASK-018 合并重复映射文档

目标：

- 使 `docs/migration/FILE_MAPPING.md` 成为唯一来源。

验收条件：

- 不存在两份内容冲突的映射文档。

验证记录：

- 未执行。`docs/development/FILE_MAPPING.md` 为空占位。

### TASK-019 统一行宽规范

目标：

- 统一代码风格文档与格式化工具的列宽规范。

验收条件：

- `CODE_STYLE.md`、`.clang-format`、`.editorconfig` 一致。

验证记录：

- 未执行。当前：CODE_STYLE 79 列；`.clang-format` `ColumnLimit: 80`；
  `.editorconfig` 为 80（部分段落 100）。

### TASK-020 统一版本标识

目标：

- 确定一个版本字符串并在全部位置使用。

验收条件：

- `CMakeLists.txt`、`README.md`、`STATUS.md`、`PROJECT.md` 一致。

验证记录：

- 未执行。当前：CMake `0.1.0`、README `0.1.0-dev`、
  STATUS/PROJECT 为“待确定”。

### TASK-021 `leaves.hpp` 决策

目标：

- 决定是否支持 C++ 头文件。

验收条件：

- 迁移映射与 `include/leaves/` 目录一致。

验证记录：

- 未执行。映射包含 `lua.hpp → include/leaves/leaves.hpp`，实际文件缺失。

### TASK-022 统一决策记录位置

目标：

- 确定决策记录的唯一位置（`docs/decisions/` 或 `docs/progress/DECISIONS.md`）。

验收条件：

- 所有文档引用一致，目录或文件实际存在。

验证记录：

- 未执行。`docs/decisions/` 不存在，`docs/progress/DECISIONS.md` 为空。

### TASK-023 同步滞后文档

目标：

- 使进度与架构文档反映实际工程文件。

验收条件：

- 不再有“CMake 未建立”“README 为空”等过期陈述。

验证记录：

- 本次已更新 `STATUS.md`、`TASKS.md`、`KNOWN_ISSUES.md`，
  并新增 `TOOLCHAIN.md`、`C23_FEATURES.md`、`BUILD.md`。
- `docs/architecture/OVERVIEW.md` 不在本次允许修改范围内，
  其滞后内容登记在 `KNOWN_ISSUES.md`。
