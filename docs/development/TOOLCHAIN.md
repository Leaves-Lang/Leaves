# Leaves 工具链

## 1. 探测环境

- 日期：2026-12-19。
- 操作系统：Windows 11（Microsoft Windows NT 10.0.26200）。
- Shell：PowerShell 5.1（5.1.26100.9818）。
- 方法：`Get-Command`、`Test-Path`、工具自带 `--version`，以及 `out/` 下的探测产物。
- 原则：只记录实际执行的结果；不可用的工具不得记为可用。

## 2. 工具清单

| 工具             | 状态       | 实际路径 / 版本 |
| ---------------- | ---------- | --------------- |
| Git              | 可用       | `C:\Program Files\Git\cmd\git.exe` |
| PowerShell       | 可用       | 5.1.26100.9818 |
| Visual Studio    | 已安装     | `D:\VisualStudio\2026` |
| MSVC 编译器      | 可用       | `D:\VisualStudio\2026\VC\Tools\MSVC\14.51.36231\bin\Hostx64\x64\cl.exe`，版本 19.51.36248（x64） |
| Windows SDK/UCRT | 已随 VS 安装 | 版本未单独记录（未验证） |
| CMake            | 可用（不在 PATH） | `D:\VisualStudio\2026\Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin\cmake.exe`，4.3.1-msvc1 |
| CTest            | 可用（不在 PATH） | 同 CMake 目录，4.3.1-msvc1 |
| Ninja            | 可用（不在 PATH） | `D:\VisualStudio\2026\Common7\IDE\CommonExtensions\Microsoft\CMake\Ninja\ninja.exe`，1.13.2 |
| clang-format     | 可用       | `D:\VisualStudio\2026\VC\Tools\Llvm\x64\bin\clang-format.exe`，22.1.3 |
| clang-tidy       | 可用       | `D:\VisualStudio\2026\VC\Tools\Llvm\x64\bin\clang-tidy.exe` |
| LLVM Clang 编译器 | **不可用** | PATH 与常见安装位置均不存在 `clang.exe` / `clang-cl.exe` |
| GNU Make         | **不可用** | 未安装 |
| GCC / MinGW / MSYS2 / WSL | **不可用** | 未安装 |
| zig              | 存在但未纳入 | `C:\zig\zig.exe`（未作为本项目工具链验证） |
| Python 3.14      | 存在但未纳入 | 用户目录（未作为项目依赖） |

## 3. PATH 与调用方式

- CMake、CTest、Ninja、clang-format、clang-tidy 均不在 PATH 中，
  必须使用绝对路径调用，或由开发脚本（`scripts/build.ps1` 等，
  当前为 0 字节占位）检测并注入。
- 不得把开发者机器上的绝对路径硬编码进项目源码或 CMake 逻辑。
- MSVC 的完整编译环境（`INCLUDE`、`LIB`、`VCINSTALLDIR`）需要在
  Visual Studio Developer PowerShell 中初始化；直接调用 `cl.exe`
  只能验证不依赖标准头与链接的场景（本次 C23 探测即如此）。

## 4. 可用性结论

可以立即进行：

- 静态检查（clang-format、clang-tidy）。
- CMake 预设列举与参数诊断。
- Git 操作。
- 在 VS 开发环境下用 MSVC 编译。

目前不可进行：

- 使用 Clang 编译（主编译器缺失）。
- 使用参考实现的 Makefile（无 GNU Make）。
- Linux / macOS 构建与测试（环境不可用）。

未验证：

- MSVC 完整标准头与链接行为。
- zig、Python 是否能作为辅助工具。

## 5. 相关文档

- `docs/development/C23_FEATURES.md`：C23 特性实测结果。
- `docs/development/BUILD.md`：构建配置与当前状态。
- `docs/progress/KNOWN_ISSUES.md`：ISSUE-001、ISSUE-002、ISSUE-003。
