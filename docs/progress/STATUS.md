# Leaves 项目状态

## 基本信息

| 项目     | 内容                                                         |
| -------- | ------------------------------------------------------------ |
| 项目名称 | Leaves                                                       |
| 基础版本 | Lua 5.5.1                                                    |
| 当前版本 | 待统一（CMake `0.1.0` / README `0.1.0-dev`，见 ISSUE-017）    |
| C 标准   | C23                                                          |
| 主编译器 | LLVM Clang                                                   |
| 当前阶段 | Phase 00 验收 / Phase 01 未开始                               |
| 最后更新 | 2026-12-19                                                   |

## 当前目标

Phase 00 工程初始化验收：核对工程配置、工具链与测试基础，
确定是否满足进入 Phase 01 的条件。

## 已完成工作

- 建立项目目录骨架（`include/`、`src/`、`tools/`、`tests/`、
  `benchmarks/`、`examples/`、`scripts/`、`docs/`、`cmake/`、`.github/`）。
- 建立 16 个 OpenCode 技能（含技术参考文件）与 8 个 Agent 定义
  （`.opencode/agents/`：1 个 primary + 7 个 subagent）。
- CMake 工程骨架：`CMakeLists.txt`、`CMakePresets.json`、
  `cmake/*.cmake`（空模块）、公共头文件骨架与工具入口占位。
- 确认参考源码位置与版本：`reference/lua-5.5.1/`，Lua 5.5.1
  （`LUA_VERSION_NUM = 505`、`LUA_RELEASE = "5.5.1"`）。
- 清点参考源码：62 个源文件（34 个 `.c`、27 个 `.h`、1 个 `.hpp`）。
- 核对文件迁移映射：62/62 覆盖，无遗漏、无多余。
- 调查 Windows 开发环境（见 `docs/development/TOOLCHAIN.md`）。
- 建立 `prompt/` 提示词库第一批 16 个文件（管理 2、模板 4、项目 8、工作流 2），
  内容逐字取自 `111.txt`。
- Phase 00 验收调查：参考源码审计、工程配置验证、独立审查、
  测试基础调查（4 个子代理），结果汇总于
  `docs/development/BUILD.md`、`C23_FEATURES.md` 与 `KNOWN_ISSUES.md`。

## 正在进行

- 修正 Phase 00 验收发现的 P2 问题（TASK-014、TASK-015）。
- 工具链准备（TASK-006）。

## 下一步计划

1. 修复 `.vscode/settings.json` 的 JSON 语法错误。
2. 补全上游 Lua 版权声明并消除 `LICENSE`/`NOTICE` 的矛盾表述。
3. 清理 `.clang-tidy` 的无效条目。
4. 安装或定位 LLVM Clang，并配置 CMake/Ninja 的调用方式。
5. Phase 01 第一个实际任务：建立参考 Lua 5.5.1 构建并记录基线行为。

## 构建状态

| 平台    | 配置    | 状态   | 说明 |
| ------- | ------- | ------ | ---- |
| Windows | Debug   | 未执行 | Clang 未安装；`cmake --preset windows-bootstrap` 实际执行失败 |
| Windows | Release | 未执行 | 同上 |
| Linux   | Debug   | 未执行 | 当前环境不可用 |
| Linux   | Release | 未执行 | 当前环境不可用 |
| macOS   | Debug   | 未执行 | 当前环境不可用 |
| macOS   | Release | 未执行 | 当前环境不可用 |

`cmake --list-presets=all` 已成功执行；但没有任何成功的
configure、build 或 test。不可用的平台不得记为通过。

## 当前阻塞项

- Windows 环境未安装 LLVM Clang（主编译器）。
- CMake 与 Ninja 位于 Visual Studio 安装目录内，不在 PATH 中。
- 没有 GNU Make，参考实现的 Makefile 不能直接运行。
- 尚无测试套件：已注册 CTest 测试数为 0。
- Linux 与 macOS 构建环境当前不可用。

详见 `docs/progress/KNOWN_ISSUES.md`。

## 下一次会话建议

先读取 `AGENTS.md`、`docs/progress/STATUS.md`、`TASKS.md`、
`KNOWN_ISSUES.md`，以及 `docs/development/TOOLCHAIN.md`、
`BUILD.md`、`C23_FEATURES.md` 与 `docs/migration/FILE_MAPPING.md`，
然后从 TASK-014 / TASK-015（P2 修正）或 TASK-006（工具链）继续。
