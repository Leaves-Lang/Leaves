# Leaves C23 政策

## 1. 目标

- 实现语言：ISO/IEC 9899:2024（C23）。
- 主编译器：LLVM Clang。
- 其他工具链：MSVC（Windows）、GCC/Clang（Linux、macOS）。
- 不使用 C++。

## 2. 基线事实（Lua 5.5.1 实测）

- Lua 5.5.1 采用 C99 风格的 C，并保留 C89 兼容路径：
  `LUA_USE_C89` 控制非 ISO C89 特性的使用。
- `luaconf.h` 在 Windows 上默认定义 `LUA_USE_WINDOWS`，
  并因此定义 `LUA_USE_C89`（“broadly, Windows is C89”）。
- `lprefix.h` 在非 C89 时设置 `_XOPEN_SOURCE`、`_LARGEFILE_SOURCE`、
  `_FILE_OFFSET_BITS`；Windows 上设置 `_CRT_SECURE_NO_WARNINGS`。
- `llimits.h` 与 `luaconf.h` 使用 `__STDC_VERSION__ >= 199901L`
  判断 C99 能力（`uintptr_t`、`intptr_t`、`snprintf`、`strtod` 十六进制等）。
- 这些兼容分支是迁移对象，不是 Leaves 的最终形态。

## 3. 基本原则

1. 优先标准 C23，而不是编译器扩展。
2. 扩展必须：有理由、被隔离、在需要时提供回退。
3. C23 现代化与行为变更分开进行。
4. 只有在完整平台矩阵上验证后，才能删除 C89/C99 兼容代码。
5. feature-test 宏（`lprefix.h` 的职责）必须保留其顺序与语义。
6. 不为了新语法而牺牲可读性或可移植性。

## 4. 推荐使用的 C23 特性

- `true` / `false` 作为关键字（不再需要 `<stdbool.h>`）。
- `nullptr`（指针上下文；`nullptr_t` 定义于 `<stddef.h>`）。
- `static_assert` 无需包含 `<assert.h>`。
- 标准属性：`[[nodiscard]]`、`[[maybe_unused]]`、`[[fallthrough]]`、
  `[[noreturn]]`、`[[deprecated]]`。
- `constexpr` 表示编译期常量（替代部分 `#define`）。
- `typeof` / `typeof_unqual`（替代 `__typeof__` 扩展）。
- 二进制字面量 `0b...` 与数字分隔符 `1'000'000`。
- `__has_include`、`__has_c_attribute` 用于能力检测。
- `#embed`：仅在工具链确认支持时用于嵌入数据文件。

使用前必须确认目标编译器支持；具体支持程度以实际编译验证为准，
不得凭版本号推断。

## 5. 谨慎处理

- C23 关键字化会与现有标识符/宏冲突：
  `bool`、`true`、`false`、`alignas`、`alignof`、`static_assert`、
  `thread_local`、`typeof`、`typeof_unqual`、`nullptr`。
  重命名或改写前先在全仓库搜索。
- `constexpr` 在头文件中的链接语义需要验证。
- 变长数组（VLA）在新代码中禁止使用（C23 中 VLA 本身也是可选特性）。
- 不依赖 C23 中可选或实现相关的部分。

## 6. 工具链矩阵

| 平台    | 编译器        | 状态                     |
| ------- | ------------- | ------------------------ |
| Windows | LLVM Clang    | 主编译器（当前未安装）   |
| Windows | MSVC          | 可用（VS 2026，19.51）    |
| Linux   | GCC / Clang   | 未在当前环境验证         |
| macOS   | Apple Clang   | 未在当前环境验证         |

C23 支持程度必须在每个编译器上实测，不得假设。

## 7. 迁移顺序

1. 让构建系统接受 C23 模式（Phase 02/07）。
2. 修复真实的不兼容与新增警告。
3. 逐个删除已证实的 C89 兼容路径，每次都有构建与测试证据。
4. 之后才机会性地采用新语法。

## 8. 验证要求

- [ ] Windows 上 Clang 构建通过。
- [ ] Windows 上 MSVC 构建通过（或其限制被明确记录）。
- [ ] Linux/macOS 构建状态如实记录（未执行就是未执行）。
- [ ] 无新增警告。
- [ ] 行为与转换前一致（回归测试、差分测试、必要的字节码对比）。
