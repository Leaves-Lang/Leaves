# Leaves C23 特性支持

## 1. 政策

- 目标标准是 ISO/IEC 9899:2024（C23），但**不假设编译器支持**：
  每项特性以实际编译结果为准（见 `docs/development/C23_POLICY.md`）。
- 主编译器是 LLVM Clang；MSVC 只是 Windows 上可用的工具链。
- 未执行的探测一律记为“未执行”，不得记为通过。

## 2. 实测：MSVC 19.51（`/std:clatest`）

- `__STDC_VERSION__` = `202312L`。
- `/std:` 支持 `c11`、`c17`、`clatest`。
- 探测文件位于 `out/c23-probe/`（临时产物，可重新生成）。

| 特性 | 结果 | 证据 |
| --- | --- | --- |
| `bool` / `true` / `false` 关键字（不含 `<stdbool.h>`） | **失败** | `error C2065: 'bool': undeclared identifier` |
| `nullptr` | **失败** | `error C2065: 'nullptr': undeclared identifier` |
| `constexpr` | **失败** | `error C2054: expected '(' to follow 'constexpr'` |
| `static_assert`（不含 `<assert.h>`） | 通过 | 文件作用域与函数作用域均可 |
| `[[nodiscard]]` | 通过 | 编译成功 |
| `typeof` | 通过 | 编译成功 |
| 二进制字面量 `0b1010u` | 通过 | 编译成功 |
| 数字分隔符 `1'000'000u` | 通过 | 编译成功 |
| CMake 的 C23 基线片段 | **失败** | 版本守卫通过，但 `bool`、`nullptr`、`constexpr` 报错 |

结论：MSVC 19.51 的 C23 支持**不完整**，当前不能替代 Clang
完成 `CMakeLists.txt` 中的 C23 基线检查。

## 3. 实测：LLVM Clang

**未执行。** 当前环境没有 `clang.exe`，无法给出任何 Clang 下的
C23 结论；不得视为通过。

## 4. CMake 特性检测策略

- `CMakeLists.txt` 使用 `check_c_source_compiles` 对基线特性逐项检测，
  并继承 `CMAKE_C_STANDARD=23`；检测失败会 `FATAL_ERROR`
  （可用 `LEAVES_BOOTSTRAP_ONLY=ON` 只做工具链检查）。
- 检测项（以 CMakeLists.txt 实际内容为准）覆盖：`typeof`、`auto`
  类型推断、空初始化、固定底层类型枚举、`stdckdint.h`、`stdbit.h`、
  `[[nodiscard]]` 等。
- 可选特性必须有回退路径；核心特性缺失时明确报错，而不是静默降级。

## 5. 编写指导

- 在 MSVC 上不要依赖 `bool`、`nullptr`、`constexpr` 作为关键字：
  需要时使用 `<stdbool.h>`、`NULL` 或既有等价写法。
- 以 Clang 的行为为准进行设计，但保持廉价的回退写法。
- 新引入的 C23 特性必须在实际编译器上验证后才能进入共享代码。
- 不使用未验证的 `#embed`、`constexpr` 头文件对象等特性。

## 6. 未验证事项

- Clang 下的全部 C23 特性。
- MSVC 在完整 VS 开发环境下的标准头支持。
- GCC / Apple Clang（Linux、macOS 不可用）。
- `#embed`、`__VA_OPT__` 等其余 C23 设施。
