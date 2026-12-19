# Leaves 构建

## 1. 构建系统

- CMake（最低版本见 `CMakeLists.txt` 第 1 行声明，README 记录为 3.31）。
- 生成器：Ninja。
- 测试：CTest。
- 预设：`CMakePresets.json`（configure / build / test / workflow 预设）。
- 语言标准：C23（`CMAKE_C_STANDARD 23`，`C_EXTENSIONS OFF`）。
- 主编译器：LLVM Clang（`CMakePresets.json` 的 `clang` 基座预设设置
  `CMAKE_C_COMPILER=clang`；`CMakeLists.txt` 对非 Clang 编译器发出警告，
  C23 基线检测失败则报错）。

## 2. 目标（由 `CMakeLists.txt` 定义）

- `leaves_static`：静态库。
- `leaves_shared`：共享库（可选）。
- `leaves_cli`：解释器（`tools/leaves/main.c`）。
- `leaves_compiler`：字节码编译器（`tools/leavesc/main.c`）。

公共头文件：`include/leaves/leaves.h`、`leavesaux.h`、`leavesconf.h`、
`leaveslib.h`、`leavesver.h`。

## 3. 选项

- 所有项目选项使用 `LEAVES_` 前缀。
- `LEAVES_BOOTSTRAP_ONLY=ON`：只做工具链检查，提前返回，
  不要求运行时源文件存在。
- 默认配置会在缺少源文件或公共头时 `FATAL_ERROR`（有意的迁移保护）。
- `LEAVES_BUILD_BENCHMARKS`、`LEAVES_BUILD_EXAMPLES`：启用时直接
  `add_subdirectory`，而对应目录尚无 `CMakeLists.txt`，当前不可用
  （见 `docs/progress/KNOWN_ISSUES.md`）。

## 4. 当前状态（2026-12-19）

| 检查 | 命令（绝对路径） | 结果 |
| --- | --- | --- |
| 预设列举 | `cmake --list-presets=all` | 成功：7 个 configure、12 个 build/test、4 个 workflow 预设 |
| Bootstrap 配置 | `cmake --preset windows-bootstrap` | **失败** |

失败原因（已实际执行确认）：

1. Ninja 不在 PATH：
   `CMake was unable to find a build program corresponding to "Ninja"`。
2. 在命令行指定 Ninja 绝对路径后，仍然失败：
   `The CMAKE_C_COMPILER: clang is not a full path and was not found in the PATH`。

因此：**当前没有成功的配置、构建或测试**。`out/build/windows-bootstrap/`
中的内容是失败的配置残留，不是可用构建。

## 5. 工具链就绪后的构建流程

先决条件：Clang 可用；Ninja 可用（PATH 或 `CMAKE_MAKE_PROGRAM`）；
CMake 可用。

```powershell
# 路径示例（以本机实际安装为准，不写入项目配置）
$cmake = 'D:\VisualStudio\2026\Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin\cmake.exe'

# 1. 列举并选择预设（不要凭记忆使用预设名）
& $cmake --list-presets=all

# 2. 配置
& $cmake --preset windows-bootstrap

# 3. 构建（使用 CMakePresets.json 中对应的 build 预设）
& $cmake --build --preset <build-preset>

# 4. 测试（tests/CMakeLists.txt 建立之后）
& $cmake --build --preset <build-preset> --target test
```

在 `tests/CMakeLists.txt` 存在之前，CTest 没有可运行的测试。

## 6. 产物与目录约定

- 构建产物一律放在 `out/`（已被 `.gitignore` 忽略）。
- 绝不在 `reference/lua-5.5.1/` 内生成任何构建产物。
- 参考实现与候选实现使用相互独立的构建目录：
  - 参考：`out/reference/...`
  - 候选：`out/build/<preset>/`
- 测试输出写入各自构建目录下的 `tests/`。

## 7. 未验证事项

- 在当前工具链下成功的 CMake 配置。
- 任何一次编译、链接或测试。
- MSVC 或 zig 作为过渡工具链的可行性（属于待决策事项）。
- Linux / macOS 构建（环境不可用）。
