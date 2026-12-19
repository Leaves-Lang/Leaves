# Leaves 平台支持

## 1. 目标平台

| 平台    | 角色             | 状态说明                     |
| ------- | ---------------- | ---------------------------- |
| Windows | 主要开发环境     | 当前唯一可验证的工具链所在平台 |
| Linux   | 支持平台         | 当前环境不可验证             |
| macOS   | 支持平台         | 当前环境不可验证             |

iOS 不在已确认的目标范围内（Lua 上游支持 iOS，但 Leaves 是否支持
需要单独决策）。

## 2. 当前开发环境（2026-12-19 实测）

- 操作系统：Windows 11（Microsoft Windows NT 10.0.26200）。
- Shell：PowerShell 5.1。
- Git：`C:\Program Files\Git\cmd\git.exe`。
- Visual Studio 2026：`D:\VisualStudio\2026`。
  - MSVC：19.51.36248（x64）。
  - CMake：4.3.1（VS 安装目录内，不在 PATH）。
  - Ninja：1.13.2（VS 安装目录内，不在 PATH）。
  - clang-format、clang-tidy：位于 VS 的 LLVM 目录。
- LLVM Clang 编译器：**未找到**（PATH 与常见安装位置均无）。
- GNU Make：**未找到**。
- GCC / MinGW / MSYS2 / WSL：**未找到**。

具体影响见 `docs/progress/KNOWN_ISSUES.md`。

## 3. 平台相关代码位置（目标）

```text
src/platform/
├── windows/
├── posix/
└── macos/
```

职责：操作系统集成、原生动态库加载、控制台交互、平台相关的文件系统行为。

参考实现中平台代码分布在：

- `lprefix.h`（feature-test 宏）
- `luaconf.h`（平台配置宏）
- `loadlib.c`（动态库加载）
- `loslib.c`、`liolib.c`、`lua.c`（文件系统、终端、readline）

## 4. 参考实现中的平台宏（实测）

`luaconf.h` / `lprefix.h` 中出现：

- `LUA_USE_WINDOWS`：Windows 特性（默认在 `_WIN32` 下启用）。
- `LUA_USE_C89`：C89 兼容路径（Windows 默认启用）。
- `LUA_USE_POSIX`：POSIX 接口。
- `LUA_USE_LINUX`：隐含 `LUA_USE_POSIX` 与 `LUA_USE_DLOPEN`。
- `LUA_USE_MACOSX`：隐含 `LUA_USE_POSIX`、`LUA_USE_DLOPEN`、`LUA_USE_READLINE`。
- `LUA_USE_IOS`：隐含 `LUA_USE_POSIX` 与 `LUA_USE_DLOPEN`。
- `LUA_USE_DLOPEN`：动态加载。
- `LUA_USE_READLINE`：REPL 的 readline 支持。
- `LUA_DL_DLL`：Windows DLL 支持。
- `_WIN32`、`_MSC_VER`、`__GNUC__`、`__STDC_VERSION__`：编译器/平台判断。

## 5. 规则

- 平台差异只表达一次：在头文件中通过宏定义，而不是到处
  `#ifdef _WIN32`。
- 永远保留通用 C 路径；平台路径是特性或优化。
- Windows 上遵守 UTF-8 路径策略（具体实现方式待设计）。
- 动态加载必须抽象：`package` 库不直接调用 `dlopen`/`LoadLibrary`。
- 控制台/readline 缺失时必须优雅降级（普通 REPL）。
- 不硬编码开发者机器路径。
- 新的平台代码至少在 Windows 与 Linux 上编译后才能合并；
  不可用的平台必须如实标记为“未执行”。

## 6. 验证要求

- [ ] 通用构建（generic）。
- [ ] Windows 构建。
- [ ] Linux 构建（在可用环境中）。
- [ ] macOS 构建（在可用环境中）。
- [ ] 各平台加载 C 模块（见 `leaves-module` 技能与迁移文档）。
