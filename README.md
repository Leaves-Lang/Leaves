<a id="top"></a>

<div align="center">

<picture>
  <source
    media="(prefers-color-scheme: dark)"
    srcset="./assets/brand/banner-dark.svg">
  <source
    media="(prefers-color-scheme: light)"
    srcset="./assets/brand/banner-light.svg">
  <img
    src="./assets/brand/banner-light.svg"
    alt="Leaves — Rooted in Lua. Growing with Modern C."
    width="100%">
</picture>

<br>

**一门植根于 Lua，以现代 C 构建的轻量级脚本语言。**

保留熟悉的 Lua 语法与运行语义，探索更现代、更清晰、更易维护的语言实现。

<br>

[![Development](https://img.shields.io/badge/status-in%20development-F59E0B?style=flat&labelColor=334155)](./ROADMAP.md)
[![Version](https://img.shields.io/badge/version-0.1.0--dev-10B981?style=flat&labelColor=334155)](./CHANGELOG.md)
[![C23](https://img.shields.io/badge/standard-C23-10B981?style=flat&logo=c&logoColor=white&labelColor=334155)](https://www.iso.org/standard/82075.html)
[![Lua](https://img.shields.io/badge/based%20on-Lua%205.5.1-6366F1?style=flat&logo=lua&logoColor=white&labelColor=334155)](https://www.lua.org/)
[![License](https://img.shields.io/badge/license-MIT-14B8A6?style=flat&labelColor=334155)](./LICENSE)

[![LLVM](https://img.shields.io/badge/LLVM-Clang-2563EB?style=flat&logo=llvm&logoColor=white&labelColor=334155)](https://clang.llvm.org/)
[![CMake](https://img.shields.io/badge/CMake-3.31%2B-0891B2?style=flat&logo=cmake&logoColor=white&labelColor=334155)](https://cmake.org/)
[![Ninja](https://img.shields.io/badge/build-Ninja-D97706?style=flat&labelColor=334155)](https://ninja-build.org/)
[![Platforms](https://img.shields.io/badge/targets-Windows%20%7C%20Linux%20%7C%20macOS-64748B?style=flat&labelColor=334155)](#platforms)

<br>

[项目介绍](#overview)
&nbsp;·&nbsp;
[语言示例](#examples)
&nbsp;·&nbsp;
[快速开始](#getting-started)
&nbsp;·&nbsp;
[架构设计](#architecture)
&nbsp;·&nbsp;
[构建指南](#building)
&nbsp;·&nbsp;
[开发路线](#roadmap)
&nbsp;·&nbsp;
[参与贡献](#contributing)

</div>

<br>

> [!IMPORTANT]
> **Leaves 正处于早期开发阶段。**
>
> 当前开发版本标识暂定为 `0.1.0-dev`，尚未发布稳定版本。
> 本文中的语言能力、命令行工具、C API 及运行时架构包含目标设计，
> 不代表所有功能均已实现或通过验证。
>
> 项目规划请参阅 [ROADMAP.md](./ROADMAP.md)，
> 变更记录请参阅 [CHANGELOG.md](./CHANGELOG.md)。

---

<a id="overview"></a>

## 01 · 项目介绍

**Leaves** 是一个基于 Lua 5.5.1 演进的独立脚本语言项目。

它以 **ISO/IEC 9899:2024（C23）** 为实现基线，
在保留 Lua 语言设计、脚本语法与核心算法的前提下，
重新组织源码结构、运行时接口、构建系统及工程基础设施。

Leaves 并不试图重新发明 Lua。

我们希望保留 Lua 最值得珍视的特性：
简洁、轻量、灵活、可嵌入，以及富有表现力的语言设计。

在此基础上，探索现代 C 为语言实现带来的可能性。

<br>

<table>
  <tr>
    <td width="33%" valign="top">
      <h3>🌿 熟悉的语法</h3>
      <p>
        保留 Lua 的脚本语法、表达式、函数、表和程序设计模型，
        降低现有脚本的迁移成本。
      </p>
    </td>
    <td width="33%" valign="top">
      <h3>⚡ 现代 C23</h3>
      <p>
        采用现代 C 语言标准，在保持行为兼容的前提下，
        逐步改善类型表达、代码清晰度与维护性。
      </p>
    </td>
    <td width="33%" valign="top">
      <h3>🪶 轻量设计</h3>
      <p>
        延续 Lua 的轻量化理念，避免不必要的依赖、
        复杂抽象和过度工程化。
      </p>
    </td>
  </tr>
  <tr>
    <td width="33%" valign="top">
      <h3>🧩 易于嵌入</h3>
      <p>
        提供独立的 Leaves C API，
        保留熟悉的栈式接口与宿主程序交互方式。
      </p>
    </td>
    <td width="33%" valign="top">
      <h3>🌍 跨平台</h3>
      <p>
        以 Windows 为主要开发环境，
        同时面向 Linux 与 macOS 设计。
      </p>
    </td>
    <td width="33%" valign="top">
      <h3>🔬 可验证演进</h3>
      <p>
        通过参考实现、差分测试、独立审查和性能基准，
        为每一次重要变更提供依据。
      </p>
    </td>
  </tr>
</table>

<br>

### 设计哲学

> **Preserve what matters. Modernize where it helps.**
>
> 保留真正重要的部分，在有价值的地方进行现代化。

Leaves 遵循以下工程原则：

- **简单优先** —— 简洁的实现优于不必要的抽象。
- **正确性优先** —— 行为兼容优于语法现代化。
- **可移植性优先** —— 标准能力优于特定编译器扩展。
- **渐进式演进** —— 每次修改都应具备明确的范围。
- **证据驱动** —— 以实际测试和测量结果评估技术决策。
- **保持可读性** —— 尊重 Lua 原始 C 代码的组织方式与风格。

---

<a id="examples"></a>

## 02 · 语言示例

Leaves 的目标是让熟悉 Lua 的开发者无需重新学习一种脚本语法。

<table>
  <tr>
    <td>
      <strong>Source</strong>
      &nbsp; <code>.leaf</code>
    </td>
    <td>
      <strong>Bytecode</strong>
      &nbsp; <code>.leafc</code>
    </td>
    <td>
      <strong>Interpreter</strong>
      &nbsp; <code>leaves</code>
    </td>
    <td>
      <strong>Compiler</strong>
      &nbsp; <code>leavesc</code>
    </td>
  </tr>
</table>

### Hello, Leaves!

```lua
-- main.leaf

local language = "Leaves"

print("Hello, " .. language .. "!")
```

预期输出：

```text
Hello, Leaves!
```

### 函数与闭包

```lua
local function counter(initial)
  local value = initial or 0

  return function(step)
    value = value + (step or 1)
    return value
  end
end

local nextValue = counter(10)

print(nextValue())    -- 11
print(nextValue())    -- 12
print(nextValue(5))   -- 17
```

### 表与迭代

```lua
local languages = {
  { name = "Lua",    kind = "Scripting" },
  { name = "Leaves", kind = "Scripting" },
  { name = "C",      kind = "Systems" }
}

for index, language in ipairs(languages) do
  print(index, language.name, language.kind)
end
```

<details>
<summary><strong>查看更多语言示例</strong></summary>

<br>

#### 元表与对象模型

```lua
local Vector = {}

Vector.__index = Vector

function Vector.new(x, y)
  return setmetatable({
    x = x,
    y = y
  }, Vector)
end

function Vector.__add(a, b)
  return Vector.new(a.x + b.x, a.y + b.y)
end

function Vector.__tostring(v)
  return string.format("(%g, %g)", v.x, v.y)
end

local a = Vector.new(10, 20)
local b = Vector.new(4, 8)

print(a + b)  -- (14, 28)
```

#### 协程

```lua
local producer = coroutine.create(function()
  for i = 1, 3 do
    coroutine.yield(i * i)
  end
end)

while coroutine.status(producer) ~= "dead" do
  local ok, value = coroutine.resume(producer)

  if not ok then
    error(value)
  end

  if value ~= nil then
    print(value)
  end
end
```

#### 模块

`math_utils.leaf`

```lua
local M = {}

function M.square(x)
  return x * x
end

function M.clamp(x, min, max)
  return math.max(min, math.min(max, x))
end

return M
```

`main.leaf`

```lua
local utils = require("math_utils")

print(utils.square(12))
print(utils.clamp(120, 0, 100))
```

模块示例依赖规划中的 `.leaf` 模块搜索路径。

#### 错误处理

```lua
local function divide(a, b)
  assert(b ~= 0, "division by zero")
  return a / b
end

local ok, result = pcall(divide, 10, 0)

if ok then
  print(result)
else
  print("Error:", result)
end
```

</details>

<br>

> [!NOTE]
> Leaves 不计划引入 `let`、`fn`、静态类型声明或其他替代 Lua
> 现有语法的新关键字。
>
> 现代化工作的重点是语言实现，而不是重新设计脚本语言。

---

<a id="getting-started"></a>

## 03 · 快速开始

以下展示 Leaves 规划中的命令行使用方式。

正式使用前，需要先完成运行时和命令行工具的构建。

### 运行脚本

```bash
leaves main.leaf
```

### 启动交互式解释器

```bash
leaves
```

### 执行内联代码

```bash
leaves -e "print('Hello, Leaves!')"
```

### 编译字节码

```bash
leavesc -o main.leafc main.leaf
```

### 运行字节码

```bash
leaves main.leafc
```

### 查看版本

```bash
leaves -v
```

<br>

```text
                  ┌───────────────────┐
                  │     main.leaf     │
                  │    Source Code    │
                  └─────────┬─────────┘
                            │
              ┌─────────────┴─────────────┐
              │                           │
              ▼                           ▼
       ┌─────────────┐             ┌─────────────┐
       │   leaves    │             │   leavesc   │
       │ Interpreter │             │  Compiler   │
       └──────┬──────┘             └──────┬──────┘
              │                           │
              │                           ▼
              │                    ┌─────────────┐
              │                    │ main.leafc  │
              │                    │  Bytecode   │
              │                    └──────┬──────┘
              │                           │
              └─────────────┬─────────────┘
                            ▼
                  ┌───────────────────┐
                  │     Leaves VM     │
                  └───────────────────┘
```

> [!WARNING]
> Leaves 使用独立的字节码标识，不承诺与 Lua 原生二进制 Chunk
> 直接兼容。
>
> 字节码也不应被视为可信或适合跨平台分发的通用交换格式。
> 不要直接加载来源不可信的二进制 Chunk。

---

<a id="embedding"></a>

## 04 · 嵌入式开发

Leaves 计划提供轻量、独立、易于集成的 C API。

保留 Lua 熟悉的栈式接口设计，
使用简短的 `lv_` 前缀建立独立的符号命名空间。

### 在 C 程序中运行脚本

以下为目标 API 示例，最终接口以实际公开头文件为准。

```c
#include <stdio.h>
#include <stdlib.h>

#include <leaves/leaves.h>
#include <leaves/leavesaux.h>
#include <leaves/leaveslib.h>

int main (void) {
  lv_State *L = lvL_newstate();

  if (L == nullptr) {
    fprintf(stderr, "cannot create Leaves state\n");
    return EXIT_FAILURE;
  }

  lvL_openlibs(L);

  if (lvL_dostring(L, "print('Hello from Leaves!')") != LV_OK) {
    const char *msg = lv_tostring(L, -1);

    fprintf(stderr, "%s\n", msg != nullptr ? msg : "unknown error");
    lv_close(L);
    return EXIT_FAILURE;
  }

  lv_close(L);
  return EXIT_SUCCESS;
}
```

### 注册原生 C 函数

```c
static int greet (lv_State *L) {
  const char *name = lvL_checkstring(L, 1);

  lv_pushfstring(L, "Hello, %s!", name);
  return 1;
}
```

```c
lv_register(L, "greet", greet);
```

在脚本中调用：

```lua
print(greet("Leaves"))
```

### API 命名

| 用途 | Lua | Leaves |
|---|---|---|
| 虚拟机状态 | `lua_State` | `lv_State` |
| 整数类型 | `lua_Integer` | `lv_Integer` |
| 浮点类型 | `lua_Number` | `lv_Number` |
| 创建状态 | `luaL_newstate()` | `lvL_newstate()` |
| 打开标准库 | `luaL_openlibs()` | `lvL_openlibs()` |
| 获取栈顶 | `lua_gettop()` | `lv_gettop()` |
| 压入整数 | `lua_pushinteger()` | `lv_pushinteger()` |
| 保护调用 | `lua_pcall()` | `lv_pcall()` |
| 关闭状态 | `lua_close()` | `lv_close()` |
| 模块入口 | `luaopen_*` | `lvopen_*` |

<details>
<summary><strong>计划提供的公开头文件</strong></summary>

<br>

```text
include/
└── leaves/
    ├── leaves.h
    ├── leavesaux.h
    ├── leavesconf.h
    ├── leaveslib.h
    └── leavesver.h
```

| Header | Responsibility |
|---|---|
| `leaves.h` | 核心公开 API |
| `leavesaux.h` | 辅助函数与扩展开发 |
| `leavesconf.h` | 编译期配置 |
| `leaveslib.h` | 标准库接口 |
| `leavesver.h` | 版本信息 |

</details>

<br>

> [!NOTE]
> Leaves 的目标是降低 Lua C API 用户的源码迁移成本，
> 而不是提供 Lua 原生 ABI 或 DLL 的直接替换。
>
> 原生模块需要根据 Leaves 接口进行适配并重新编译。

---

<a id="architecture"></a>

## 05 · 架构设计

Leaves 延续 Lua 的核心执行模型，
通过清晰的源码分层和模块边界组织语言实现。

```mermaid
flowchart TD
    Script[".leaf Source"]
    Host["Host Application"]
    CLI["Leaves CLI"]
    API["C API"]
    Lexer["Lexer"]
    Parser["Parser"]
    Codegen["Code Generator"]
    Bytecode[".leafc Bytecode"]
    Loader["Bytecode Loader"]
    VM["Virtual Machine"]
    Runtime["Core Runtime"]
    Stdlib["Standard Libraries"]
    Memory["Memory and GC"]
    Platform["Platform Layer"]

    Script --> CLI
    CLI --> API
    Host --> API

    API --> Lexer
    Lexer --> Parser
    Parser --> Codegen

    Codegen --> VM
    Codegen --> Bytecode
    Bytecode --> Loader
    Loader --> VM

    API --> VM
    API --> Stdlib

    VM --> Runtime
    Stdlib --> Runtime
    Runtime --> Memory
    Stdlib --> Platform
    Runtime --> Platform

    classDef input fill:#064E3B,stroke:#10B981,color:#ECFDF5
    classDef compiler fill:#164E63,stroke:#06B6D4,color:#ECFEFF
    classDef runtime fill:#1E3A5F,stroke:#60A5FA,color:#EFF6FF
    classDef system fill:#334155,stroke:#94A3B8,color:#F8FAFC

    class Script,Host,Bytecode input
    class Lexer,Parser,Codegen,Loader compiler
    class VM,Runtime,Memory runtime
    class API,CLI,Stdlib,Platform system
```

*目标架构示意图，展示主要职责与执行关系，不代表完整的源码依赖图。*

### 核心子系统

| 子系统 | 主要职责 | 目标目录 |
|---|---|---|
| **Core** | 值类型、对象、状态、字符串、表 | `src/core/` |
| **Memory** | 内存分配、对象生命周期、垃圾回收 | `src/memory/` |
| **Compiler** | 词法分析、语法分析、代码生成 | `src/compiler/` |
| **VM** | 指令执行、调用链、运行时调度 | `src/vm/` |
| **API** | 宿主接口、栈操作、辅助函数 | `src/api/` |
| **Standard Library** | 标准库与模块系统 | `src/stdlib/` |
| **Platform** | 平台差异与操作系统适配 | `src/platform/` |
| **Tools** | 解释器与字节码编译器 | `tools/` |

<details>
<summary><strong>查看目标项目目录结构</strong></summary>

<br>

```text
Leaves/
│
├── .opencode/                AI engineering
│   ├── agents/
│   ├── commands/
│   └── skills/
│
├── assets/                   Project assets
│   └── brand/
│
├── benchmarks/               Performance benchmarks
├── cmake/                    CMake modules
│
├── docs/                     Documentation
│   ├── architecture/
│   ├── decisions/
│   ├── development/
│   ├── migration/
│   └── progress/
│
├── examples/                 Example programs
│
├── include/                  Public headers
│   └── leaves/
│
├── prompt/                   Prompt library
│
├── reference/                Read-only reference sources
│   └── lua-5.5.1/
│
├── scripts/                  Development scripts
│
├── src/                      Runtime implementation
│   ├── api/
│   ├── compiler/
│   ├── core/
│   ├── memory/
│   ├── platform/
│   ├── stdlib/
│   └── vm/
│
├── tests/                    Test suites
│
├── tools/                    Command-line tools
│   ├── leaves/
│   └── leavesc/
│
├── AGENTS.md
├── CHANGELOG.md
├── CMakeLists.txt
├── CMakePresets.json
├── LICENSE
├── NOTICE
├── README.md
└── ROADMAP.md
```

该目录结构为目标布局，可能随迁移阶段逐步建立和调整。

</details>

---

<a id="compatibility"></a>

## 06 · 与 Lua 的关系

Leaves 并非 Lua 的官方发行版本。

它以 Lua 5.5.1 为参考实现，
在保留脚本语言行为的基础上建立独立的工程体系。

### 项目对比

| 特性 | Lua | Leaves |
|---|---|---|
| 项目名称 | Lua | **Leaves** |
| 实现语言 | C | **C23** |
| 脚本扩展名 | `.lua` | **`.leaf`** |
| 字节码扩展名 | `.luac`（常用） | **`.leafc`** |
| 解释器 | `lua` | **`leaves`** |
| 字节码编译器 | `luac` | **`leavesc`** |
| 核心 C API | `lua_` | **`lv_`** |
| 辅助 C API | `luaL_` | **`lvL_`** |
| 模块入口 | `luaopen_` | **`lvopen_`** |
| 公共宏 | `LUA_` | **`LV_`** |
| 模块路径 | `LUA_PATH` | **`LEAVES_PATH`** |
| 原生模块路径 | `LUA_CPATH` | **`LEAVES_CPATH`** |
| 初始化环境变量 | `LUA_INIT` | **`LEAVES_INIT`** |
| 构建系统 | Makefile 等 | **CMake + Ninja** |
| 字节码标识 | Lua | **独立标识** |

### 兼容性目标

| 能力 | 目标 | 说明 |
|---|:---:|---|
| Lua 脚本语法 | 🟢 | 保持兼容 |
| 表达式与控制流 | 🟢 | 保持行为 |
| 函数与闭包 | 🟢 | 保持行为 |
| 表与元方法 | 🟢 | 保持行为 |
| 数值运算 | 🟢 | 保持语义 |
| 协程 | 🟢 | 保持行为 |
| 垃圾回收语义 | 🟢 | 保持可观察行为 |
| 标准库 | 🟢 | 尽可能兼容 |
| 模块系统 | 🟡 | 扩展名和搜索路径适配 |
| CLI 参数 | 🟡 | 保留熟悉的使用方式 |
| Lua C API 源码 | 🟡 | 需要名称与接口适配 |
| Lua 原生 C ABI | ⚪ | 不作为兼容目标 |
| Lua 原生字节码 | ⚪ | 不作为兼容目标 |
| Lua 原生 DLL | ⚪ | 不作为兼容目标 |

🟢 保留目标　·　🟡 需要适配　·　⚪ 非兼容目标

以上为设计目标，不是测试通过状态。

---

<a id="modern-c"></a>

## 07 · Modern C23

Leaves 使用 C23 作为长期实现基线。

C23 的正式标准为
[ISO/IEC 9899:2024](https://www.iso.org/standard/82075.html)。

采用新标准并不意味着必须将每一行代码改写为最新语法。
我们只在能够改善正确性、表达能力或维护性的地方引入新特性。

### 现代化方向

| C23 Feature | Application |
|---|---|
| `bool` | 表达真正的布尔状态 |
| `true` / `false` | 提高条件语义清晰度 |
| `nullptr` | 表达适用的空指针语义 |
| `constexpr` | 编译期对象常量 |
| `static_assert` | 编译期不变量检查 |
| `alignof` | 数据布局与对齐检查 |
| `typeof` | 适当的类型推导 |
| `[[nodiscard]]` | 关键返回值检查 |
| `[[maybe_unused]]` | 条件编译与未使用声明 |
| `[[fallthrough]]` | 显式分支贯穿 |
| `<stdckdint.h>` | 适用的受检整数运算 |
| `<stdbit.h>` | 标准化位操作 |

部分特性依赖编译器与标准库的实际支持，
由构建系统分别检测。

<details>
<summary><strong>查看现代化原则与示例</strong></summary>

<br>

#### 更清晰的布尔语义

```c
static bool isempty (const Buffer *b) {
  return b->size == 0;
}
```

仅用于确实表达布尔含义、且不影响既有接口契约的场景。

#### 编译期检查

```c
static_assert(sizeof(Instruction) == 4,
              "unexpected instruction size");
```

仅在项目已经明确要求该数据布局时使用。

#### 空指针语义

```c
if (p == nullptr)
  return;
```

不对所有已有 `NULL` 或整数零表达式执行机械替换。

#### 安全的分配大小计算

```c
#if LEAVES_HAS_STDCKDINT
#include <stdckdint.h>
#endif

#include <stdint.h>
#include <stddef.h>

static bool getsize (size_t n, size_t size, size_t *result) {
#if LEAVES_HAS_STDCKDINT
  return !ckd_mul(result, n, size);
#else
  if (size != 0 && n > SIZE_MAX / size)
    return false;

  *result = n * size;
  return true;
#endif
}
```

示例函数仅在返回 `true` 时提供可使用的结果。

受检整数运算适用于分配大小等场景，
不能直接替换脚本整数回绕等已有语言语义。

</details>

<br>

### 我们不会为了现代化而现代化

- 不机械替换所有宏。
- 不将所有 `int` 改成 `bool`。
- 不强制使用类型推导。
- 不随意改变对象内存布局。
- 不改变 Lua 数值运算语义。
- 不移除必要的 GC 屏障。
- 不依赖未经验证的编译器行为。
- 不使用尚未证明有效的微优化。

---

<a id="building"></a>

## 08 · 构建指南

Leaves 采用 CMake Presets 管理构建环境，
并使用 Ninja 作为主要构建后端。

### 环境要求

| 工具 | 推荐配置 | 用途 |
|---|---|---|
| [LLVM Clang](https://clang.llvm.org/) | 19+，以特性检测为准 | C23 编译器 |
| [CMake](https://cmake.org/) | 3.31+ | 构建系统 |
| [Ninja](https://ninja-build.org/) | 近期稳定版本 | 构建后端 |
| [Git](https://git-scm.com/) | 近期稳定版本 | 版本控制 |
| [Windows SDK](https://developer.microsoft.com/windows/downloads/windows-sdk/) | Windows 开发环境 | 系统头文件与库 |
| [clang-format](https://clang.llvm.org/docs/ClangFormat.html) | 与 LLVM 工具链匹配 | 代码格式化 |
| [clang-tidy](https://clang.llvm.org/extra/clang-tidy/) | 与 LLVM 工具链匹配 | 静态分析 |

### 检查开发环境

```powershell
clang --version
cmake --version
ninja --version
git --version
```

查看当前可用的构建预设：

```powershell
cmake --list-presets=all
```

### 工程初始化

在运行时源码尚未完整迁移时，可以使用 Bootstrap 模式，
检查编译器、链接环境与 C23 基础能力。

```powershell
cmake --preset windows-bootstrap
```

> [!TIP]
> Windows 下建议在 Developer PowerShell 中执行构建命令，
> 并确保 LLVM、Windows SDK、UCRT 及所需链接工具可以被正确发现。

> [!NOTE]
> Bootstrap 只检查工程配置与工具链能力，
> 不生成完整的 Leaves 运行时、解释器或字节码编译器。

### Windows

完成必要的生产源码迁移后，使用以下构建流程。

#### Debug

```powershell
cmake --preset windows-clang-debug
cmake --build --preset windows-clang-debug
ctest --preset windows-clang-debug
```

#### Release

```powershell
cmake --preset windows-clang-release
cmake --build --preset windows-clang-release
ctest --preset windows-clang-release
```

#### 一键工作流

```powershell
cmake --workflow --preset windows-debug
```

<details>
<summary><strong>Linux 构建</strong></summary>

<br>

```bash
cmake --preset linux-bootstrap
```

```bash
cmake --preset linux-clang-debug
cmake --build --preset linux-clang-debug
ctest --preset linux-clang-debug
```

```bash
cmake --preset linux-clang-release
cmake --build --preset linux-clang-release
ctest --preset linux-clang-release
```

</details>

<details>
<summary><strong>macOS 构建</strong></summary>

<br>

```bash
cmake --preset macos-bootstrap
```

```bash
cmake --preset macos-clang-debug
cmake --build --preset macos-clang-debug
ctest --preset macos-clang-debug
```

```bash
cmake --preset macos-clang-release
cmake --build --preset macos-clang-release
ctest --preset macos-clang-release
```

Apple Clang 与 LLVM Clang 的版本和 C23 支持能力可能不同，
请以实际的构建检测结果为准。

</details>

<details>
<summary><strong>构建选项</strong></summary>

<br>

| Option | Default | Description |
|---|:---:|---|
| `LEAVES_BOOTSTRAP_ONLY` | `OFF` | 仅验证工具链 |
| `LEAVES_BUILD_STATIC` | `ON` | 构建静态库 |
| `LEAVES_BUILD_SHARED` | `OFF` | 构建动态库 |
| `LEAVES_BUILD_INTERPRETER` | `ON` | 构建解释器 |
| `LEAVES_BUILD_COMPILER` | `ON` | 构建字节码编译器 |
| `LEAVES_BUILD_TESTS` | `ON` | 构建测试 |
| `LEAVES_BUILD_EXAMPLES` | `OFF` | 构建示例 |
| `LEAVES_BUILD_BENCHMARKS` | `OFF` | 构建性能基准 |
| `LEAVES_ENABLE_WARNINGS` | `ON` | 编译警告 |
| `LEAVES_WARNINGS_AS_ERRORS` | `OFF` | 警告视为错误 |
| `LEAVES_ENABLE_ASAN` | `OFF` | AddressSanitizer |
| `LEAVES_ENABLE_UBSAN` | `OFF` | UndefinedBehaviorSanitizer |
| `LEAVES_ENABLE_LTO` | `OFF` | 链接时优化 |

以上选项对应工程配置设计，具体可用性以当前源码、
工具链与 CMake 配置为准。

</details>

<details>
<summary><strong>构建产物</strong></summary>

<br>

```text
out/
├── build/
│   ├── windows-bootstrap/
│   ├── windows-clang-debug/
│   │   ├── bin/
│   │   │   ├── leaves.exe
│   │   │   └── leavesc.exe
│   │   └── lib/
│   │       └── leaves_static.lib
│   └── windows-clang-release/
│
└── install/
    └── windows-clang-release/
        ├── bin/
        ├── include/
        └── lib/
```

该结构展示目标构建布局，不代表当前已经生成对应产物。

安装已构建的 Release 版本：

```powershell
cmake --install out/build/windows-clang-release
```

</details>

---

<a id="platforms"></a>

## 09 · 平台支持

Leaves 的设计目标是保持跨平台能力，同时尊重不同操作系统的原生特性。

| Platform | Compiler | Architecture | Target |
|---|---|---|---|
| Windows | LLVM Clang + Windows SDK | x86-64 | 主要开发平台 |
| Linux | LLVM Clang | x86-64 | 支持目标 |
| macOS | Clang | ARM64 | 支持目标 |
| macOS | Clang | x86-64 | 支持目标 |
| Linux | LLVM Clang | ARM64 | 后续验证目标 |
| Windows | LLVM Clang | ARM64 | 后续验证目标 |

平台支持情况需要通过对应平台的实际构建与测试确认。

### 原生库命名

| Platform | Static Library | Shared Library |
|---|---|---|
| Windows | `leaves_static.lib` | `leaves.dll` |
| Linux | `libleaves.a` | `libleaves.so` |
| macOS | `libleaves.a` | `libleaves.dylib` |

### 平台设计原则

- 平台差异集中管理。
- 核心运行时尽量保持标准 C 实现。
- Windows 原生路径处理明确 UTF-8 与 UTF-16 边界。
- 保持脚本字符串的二进制安全特性。
- 不将所有字符串强制解释为 UTF-8。
- 避免向公共 API 泄漏不必要的平台实现细节。

---

<a id="testing"></a>

## 10 · 正确性与测试

语言实现的正确性不能仅通过编译成功来证明。

Leaves 计划使用未经修改的 Lua 5.5.1 作为主要行为参考，
建立可重复执行的差分测试体系。

```mermaid
flowchart LR
    Tests["Test Cases"]
    Ref["Lua 5.5.1"]
    Candidate["Leaves"]
    A["Reference Results"]
    B["Candidate Results"]
    Compare{"Compare"}
    Pass["Equivalent"]
    Fail["Investigate"]

    Tests --> Ref
    Tests --> Candidate

    Ref --> A
    Candidate --> B

    A --> Compare
    B --> Compare

    Compare -->|Match| Pass
    Compare -->|Difference| Fail

    classDef normal fill:#334155,stroke:#94A3B8,color:#F8FAFC
    classDef reference fill:#1E3A5F,stroke:#60A5FA,color:#EFF6FF
    classDef candidate fill:#064E3B,stroke:#10B981,color:#ECFDF5
    classDef warning fill:#78350F,stroke:#F59E0B,color:#FFFBEB

    class Tests,A,B,Compare normal
    class Ref reference
    class Candidate,Pass candidate
    class Fail warning
```

### 测试矩阵

| Category | Coverage |
|---|---|
| Unit Tests | 独立功能与内部组件 |
| Integration Tests | 子系统协作 |
| Differential Tests | Lua 参考行为对比 |
| Regression Tests | 已修复问题防回归 |
| C API Tests | 嵌入式开发接口 |
| Bytecode Tests | 字节码编译与加载往返 |
| GC Tests | 弱表、终结器、对象生命周期 |
| Stress Tests | 栈增长、大量对象、复杂调用 |
| Allocation Tests | 分配失败与资源清理 |
| Sanitizer Tests | 内存错误与未定义行为 |
| Platform Tests | 不同操作系统的行为 |
| Performance Tests | 性能变化与回归 |

### 差分测试关注内容

- 脚本退出状态。
- 标准输出与标准错误。
- 数值计算结果。
- 错误类型与传播行为。
- 脚本产生的文件内容。
- 标准库行为。
- 协程与元方法行为。

仅对明确允许的品牌、路径及非确定性差异进行必要处理，
避免无意中掩盖真实的行为回归。

---

<a id="performance"></a>

## 11 · 性能策略

**正确性先于性能，测量先于优化。**

Leaves 不以未经验证的性能宣传作为开发目标。

每一项重要优化都应拥有明确的动机、
可重复的基准测试和相应的正确性保障。

### 关注方向

| 方向 | 潜在研究内容 |
|---|---|
| VM | 指令执行与调度开销 |
| Tables | 查找、插入与扩容 |
| Strings | 字符串驻留与哈希 |
| Memory | 分配频率与内存占用 |
| GC | 回收开销与暂停时间 |
| Compiler | 脚本加载与编译速度 |
| API | 宿主调用成本 |
| Startup | 解释器启动开销 |

### 优化流程

```text
    Establish Baseline
            │
            ▼
       Measure Cost
            │
            ▼
     Identify Bottleneck
            │
            ▼
     Implement One Change
            │
            ▼
     Verify Correctness
            │
            ▼
       Benchmark Again
            │
            ▼
      Review and Decide
```

所有性能结论均应注明：

- 编译器与版本。
- 编译参数与构建配置。
- 操作系统与硬件环境。
- 参考版本。
- 测试输入与重复次数。
- 测量结果及波动范围。

在具备可靠的基准数据之前，不承诺特定的性能提升比例。

---

<a id="roadmap"></a>

## 12 · 开发路线

Leaves 采用渐进式开发策略。

首先建立可靠的工程与参考行为基线，
再逐步完成结构迁移、独立命名、现代化和性能优化。

| Milestone | Focus | Objective |
|---|---|---|
| `0.1.0` | **Foundation** | 工程初始化、参考实现、构建与测试 |
| `0.2.0` | **Identity** | 目录重组、独立命名、文件格式 |
| `0.3.0` | **Modern C** | C23 基础现代化 |
| `0.4.0` | **Runtime** | 对象系统、内存与垃圾回收 |
| `0.5.0` | **Compiler** | 词法、语法与代码生成 |
| `0.6.0` | **Virtual Machine** | 虚拟机与执行模型 |
| `0.7.0` | **Libraries** | 标准库与模块系统 |
| `0.8.0` | **Performance** | 平台适配、性能分析与局部优化 |
| `0.9.0` | **Stabilization** | 稳定性与发布准备 |
| `1.0.0` | **Stable** | 首个稳定版本目标 |

这些版本为规划中的里程碑，不代表发布日期或完成承诺。

<details>
<summary><strong>查看完整开发阶段</strong></summary>

<br>

| Phase | Development Area |
|---|---|
| 00 | 工程基础设施 |
| 01 | Lua 参考实现基线 |
| 02 | 构建系统 |
| 03 | 自动化测试 |
| 04 | 文件结构重组 |
| 05 | 品牌与 API 命名 |
| 06 | 文件及字节码标识 |
| 07 | C23 基础现代化 |
| 08 | 核心对象系统 |
| 09 | 内存管理与垃圾回收 |
| 10 | 编译器 |
| 11 | 虚拟机 |
| 12 | 标准库与模块 |
| 13 | 跨平台适配 |
| 14 | 性能分析与优化 |
| 15 | 稳定性与发布 |

</details>

<br>

<div align="center">

**[查看完整开发路线 →](./ROADMAP.md)**

</div>

---

<a id="development"></a>

## 13 · 开发与维护

Leaves 使用现代 C 工程工具链，
并保留接近 Lua 原始实现的代码风格。

### 开发工具

| Tool | Responsibility |
|---|---|
| LLVM Clang | C23 编译 |
| CMake | 构建系统 |
| Ninja | 增量构建 |
| CTest | 测试管理 |
| clangd | 代码索引与语言服务 |
| clang-format | 辅助代码格式化 |
| clang-tidy | 静态分析 |
| AddressSanitizer | 内存诊断 |
| UndefinedBehaviorSanitizer | 未定义行为诊断 |
| OpenCode | AI 辅助开发 |

### 代码风格

```c
static int add (int a, int b) {
  return a + b;
}
```

- 使用 2 个空格缩进。
- 保留 Lua 风格的函数定义。
- 函数调用时不添加额外空格。
- 指针符号靠近变量名称。
- 尽量保持简洁的局部变量命名。
- 源码注释使用英文。
- 项目文档使用中文。
- 新增源码使用 UTF-8 和 LF。

<details>
<summary><strong>AI 辅助工程体系</strong></summary>

<br>

Leaves 将 AI 辅助开发作为工程基础设施的一部分，
用于源码研究、任务拆解、实现、测试、审查与文档维护。

```text
                    Project Instructions
                          AGENTS.md
                              │
                              ▼
                     leaves-architect
                              │
              ┌───────────────┴───────────────┐
              │                               │
              ▼                               ▼
        Specialized Skills               Prompt Library
              │                               │
              └───────────────┬───────────────┘
                              ▼
                       Specialized Agents
                              │
                              ▼
                    Verification and Review
                              │
                              ▼
                       Project Knowledge
```

#### Agent 分工

| Agent | Responsibility |
|---|---|
| `leaves-architect` | 项目架构与任务协调 |
| `leaves-researcher` | 参考源码研究 |
| `leaves-engineer` | 通用工程与平台开发 |
| `leaves-runtime` | 运行时、GC 与虚拟机 |
| `leaves-compiler` | 编译器与字节码 |
| `leaves-tester` | 测试与验证 |
| `leaves-optimizer` | 性能分析与优化 |
| `leaves-reviewer` | 独立代码审查 |

#### 工程配置

| Path | Purpose |
|---|---|
| [`AGENTS.md`](./AGENTS.md) | 全局工程规则 |
| `.opencode/agents/` | Agent 定义 |
| `.opencode/skills/` | 专业知识 |
| `.opencode/commands/` | 快捷工作流 |
| `prompt/` | 任务提示词 |
| `docs/decisions/` | 技术决策 |
| `docs/progress/` | 项目记忆与开发进度 |

AI 辅助开发不会替代实际测试、技术审查或人工决策。

Agent 生成的实现与人工实现遵循相同的验收标准。

</details>

---

<a id="documentation"></a>

## 14 · 项目文档

### 核心文档

| Document | Description |
|---|---|
| [README.md](./README.md) | 项目介绍与使用指南 |
| [ROADMAP.md](./ROADMAP.md) | 开发路线与阶段目标 |
| [CHANGELOG.md](./CHANGELOG.md) | 项目变更记录 |
| [AGENTS.md](./AGENTS.md) | AI 辅助开发规范 |
| [LICENSE](./LICENSE) | 开源许可证 |
| [NOTICE](./NOTICE) | 项目来源与版权声明 |

### 文档规划

```text
docs/
├── architecture/       架构设计
├── decisions/          架构决策记录
├── development/        开发指南
├── migration/          迁移与符号映射
└── progress/           工程进度
```

### 参考资料

- [Lua Official Website](https://www.lua.org/)
- [Lua 5.5 Reference Manual](https://www.lua.org/manual/5.5/)
- [Lua 5.5 Source Browser](https://www.lua.org/source/5.5/)
- [Lua Test Suites](https://www.lua.org/tests/)
- [Lua License](https://www.lua.org/license.html)
- [ISO/IEC 9899:2024](https://www.iso.org/standard/82075.html)
- [WG14 — C Standards Committee](https://www.open-std.org/jtc1/sc22/wg14/)
- [Clang C Language Status](https://clang.llvm.org/c_status.html)
- [LLVM Documentation](https://llvm.org/docs/)
- [CMake Documentation](https://cmake.org/documentation/)

具体迁移与兼容性判断应以经过版本确认的 Lua 5.5.1
参考源码为准，而不是其他版本的在线源码。

---

<a id="contributing"></a>

## 15 · 参与贡献

欢迎对编程语言、编译器、虚拟机和现代 C 感兴趣的开发者参与。

可以从以下方向开始：

- 修正文档错误。
- 补充行为兼容测试。
- 改善构建系统。
- 验证不同平台的兼容性。
- 研究 Lua 原始实现。
- 修复已确认的运行时问题。
- 提供可复现的性能测量。

### 提交变更前

请确认：

- [ ] 修改具有明确的目标。
- [ ] 修改范围与任务一致。
- [ ] 未引入不必要的依赖。
- [ ] 未修改只读参考源码。
- [ ] 保留必要的上游版权声明。
- [ ] 遵循项目代码风格。
- [ ] 已添加或更新相关测试。
- [ ] 已执行适用的构建与验证。
- [ ] 明确说明尚未验证的行为。
- [ ] 性能变更附带可复现的测量结果。

### 提交信息建议

采用清晰的分类与作用域。

```text
feat(runtime): add state initialization
fix(gc): preserve object reachability
refactor(core): reorganize object declarations
build(cmake): detect optional C23 features
test(vm): add arithmetic regression cases
perf(table): reduce redundant lookups
docs(api): document stack operations
```

较大的架构修改应先进行设计讨论，
避免将多个独立的语义变化混合在一次提交中。

---

<a id="faq"></a>

## 16 · 常见问题

<details>
<summary><strong>为什么叫 Leaves？</strong></summary>

<br>

Leaves 意为叶子。

这个名字代表生长、轻盈与自然演进。

Lua 是项目的重要技术根基，而 Leaves 希望在这一基础上，
探索属于自己的现代实现方式。

</details>

<details>
<summary><strong>Leaves 是 Lua 的替代品吗？</strong></summary>

<br>

Leaves 是一个独立的实验性语言实现项目，
不是 Lua 官方项目，也不以取代 Lua 为目标。

项目希望保留 Lua 熟悉的语言行为，
同时拥有独立的源码组织、构建系统与开发方向。

</details>

<details>
<summary><strong>现有 Lua 脚本可以直接使用吗？</strong></summary>

<br>

保持 Lua 脚本语法和运行语义是 Leaves 的核心目标。

普通脚本预计只需要很少的适配，
但涉及模块搜索路径、环境变量、原生扩展、版本标识和平台行为的程序
可能需要额外调整。

实际兼容性取决于运行时实现和测试结果。

</details>

<details>
<summary><strong>为什么使用 C23，而不是 C++ 或 Rust？</strong></summary>

<br>

Lua 的原始实现具有紧凑、直接且高度成熟的 C 语言设计。

继续使用 C 可以保留原有实现的技术优势，
减少跨语言重写带来的额外复杂度，并逐步采用现代标准能力。

</details>

<details>
<summary><strong>C23 和 C24 是什么关系？</strong></summary>

<br>

本项目采用的是 ISO/IEC 9899:2024。

该标准通常称为 C23，并于 2024 年正式发布。

构建系统使用 CMake 的 `C_STANDARD 23`，
Clang 对应的标准模式为 `-std=c23`。

</details>

<details>
<summary><strong>Leaves 会添加新的语言语法吗？</strong></summary>

<br>

当前没有此类计划。

Leaves 的主要目标是现代化语言实现，
而不是重新设计 Lua 的脚本语法。

</details>

<details>
<summary><strong>Leaves 会比 Lua 更快吗？</strong></summary>

<br>

目前没有未经验证的性能承诺。

Leaves 将在建立可靠的参考行为与性能基线后，
针对实际瓶颈进行局部优化。

性能提升需要由可重复的基准数据证明。

</details>

<details>
<summary><strong>会实现 JIT 编译器吗？</strong></summary>

<br>

JIT 不属于当前开发目标。

现阶段优先完成可靠的运行时、编译器、
虚拟机、标准库及跨平台支持。

</details>

<details>
<summary><strong>Lua 编译后的字节码可以直接加载吗？</strong></summary>

<br>

Leaves 计划使用独立的字节码标识，
不将 Lua 原生二进制 Chunk 兼容性作为开发目标。

建议使用源脚本重新编译。

</details>

<details>
<summary><strong>为什么使用 .leaf 和 .leafc？</strong></summary>

<br>

`.leaf` 表示 Leaves 源脚本。

`.leafc` 表示经过编译的 Leaves 字节码。

独立扩展名有助于区分语言工具链、模块路径和二进制文件格式。

</details>

<details>
<summary><strong>是否支持 Windows？</strong></summary>

<br>

Windows 是主要开发环境，
计划采用 LLVM Clang、Windows SDK、CMake 和 Ninja。

Linux 与 macOS 同样属于支持目标。

</details>

---

<a id="acknowledgements"></a>

## 17 · 致谢

Leaves 建立在 Lua 长期积累的语言设计与工程实践之上。

特别感谢 Lua 的原始作者：

- **Roberto Ierusalimschy**
- **Luiz Henrique de Figueiredo**
- **Waldemar Celes**

感谢 Lua 社区，以及 LLVM、Clang、CMake、Ninja
等开源项目的维护者和贡献者。

<div align="center">

<br>

**Standing on the shoulders of giants.**

<br>

[Lua](https://www.lua.org/)
&nbsp; · &nbsp;
[LLVM](https://llvm.org/)
&nbsp; · &nbsp;
[Clang](https://clang.llvm.org/)
&nbsp; · &nbsp;
[CMake](https://cmake.org/)
&nbsp; · &nbsp;
[Ninja](https://ninja-build.org/)

</div>

---

<a id="license"></a>

## 18 · 开源许可

Leaves 采用 MIT License。

基于 Lua 的源码及其衍生部分保留原始作者的版权声明和许可条款。

Leaves 是独立维护的项目，
不属于 Lua 官方发行版本，也不代表 Lua 官方团队。

详细信息请参阅：

- [LICENSE](./LICENSE)
- [NOTICE](./NOTICE)
- [Lua 官方许可证](https://www.lua.org/license.html)

---

<div align="center">

<img
  src="./assets/brand/logo.svg"
  width="84"
  height="84"
  alt="Leaves">

### Leaves

**Rooted in Lua. Growing with Modern C.**

<sub>Lightweight by design. Modern by choice.</sub>

<br>
<br>

[返回顶部 ↑](#top)

</div>
