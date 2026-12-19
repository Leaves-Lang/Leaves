# Leaves 依赖关系

本文件记录基于 `reference/lua-5.5.1/src/` 实测的依赖关系，以及 Leaves 的目标依赖规则。

## 1. 头文件直接包含统计（实测）

统计方法：解析每个 `.c`/`.h` 文件中的 `#include "..."` 行。

| 头文件       | 总计 | .c  | .h  |
| ------------ | ---- | --- | --- |
| `lua.h`      | 40   | 32  | 8   |
| `lprefix.h`  | 34   | 34  | 0   |
| `lobject.h`  | 30   | 17  | 13  |
| `lstate.h`   | 22   | 17  | 5   |
| `llimits.h`  | 22   | 14  | 8   |
| `ldo.h`      | 17   | 16  | 1   |
| `ldebug.h`   | 17   | 17  | 0   |
| `lauxlib.h`  | 14   | 14  | 0   |
| `lstring.h`  | 14   | 14  | 0   |
| `lmem.h`     | 14   | 13  | 1   |
| `lgc.h`      | 13   | 12  | 1   |
| `ltable.h`   | 13   | 13  | 0   |
| `lualib.h`   | 12   | 12  | 0   |
| `lzio.h`     | 9    | 4   | 5   |
| `lfunc.h`    | 9    | 9   | 0   |
| `ltm.h`      | 9    | 7   | 2   |
| `lopcodes.h` | 8    | 7   | 1   |
| `lapi.h`     | 8    | 8   | 0   |
| `lvm.h`      | 8    | 8   | 0   |
| `lundump.h`  | 5    | 5   | 0   |
| `llex.h`     | 5    | 4   | 1   |
| `lparser.h`  | 5    | 4   | 1   |
| `lcode.h`    | 3    | 3   | 0   |
| `lctype.h`   | 3    | 3   | 0   |
| `lopnames.h` | 3    | 3   | 0   |
| `luaconf.h`  | 2    | 0   | 2   |
| `ljumptab.h` | 1    | 1   | 0   |

关键结论：

- `lprefix.h` 被全部 34 个 `.c` 文件首先包含，且从不被头文件包含。
- `luaconf.h` 只被 `lua.h` 与 `lauxlib.h` 包含，配置总是经由公共头文件到达。
- `lua.h` 被 32 个 `.c` 直接包含；另外 2 个（`lctype.c`、`lopcodes.c`）
  通过各自头文件间接获得。
- `lobject.h` 是类型系统的枢纽（30 次包含，其中 13 次来自头文件）。

## 2. 头文件层次（实测）

```text
luaconf.h                  (系统头 + 配置)
   ▲
lua.h ────────────┐
   ▲              │
llimits.h         │
   ▲              │
lobject.h ◀── ltm.h
   ▲              ▲
lstate.h ─────────┘
   ▲     ▲
   │     └──────── lzio.h ◀── lmem.h ◀── llimits.h
   │
lgc.h ──▶ lstring.h ──▶ lfunc.h ──▶ ltable.h

编译器侧：
lzio.h ◀── llex.h ◀── lparser.h ◀── lcode.h
lobject.h ◀── lopcodes.h
ldo.h ──▶ lvm.h
ldebug.h ──▶ lstate.h
```

## 3. 各模块直接依赖（摘自实测 include）

- **API**：`lapi.c` → lprefix、lua、lapi、ldebug、ldo、lfunc、lgc、lmem、
  lobject、lstate、lstring、ltable、ltm、lundump、lvm。
  `lapi.h` → llimits、lstate。`lauxlib.c` → lprefix、lua、lauxlib、llimits。
- **Core**：`lobject.c` → lprefix、lua、lctype、ldebug、ldo、lmem、lobject、
  lstate、lstring、lvm；`lstate.c` → lprefix、lua、lapi、ldebug、ldo、lfunc、
  lgc、llex、lmem、lstate、lstring、ltable、ltm；`lfunc.c` → lprefix、lua、
  ldebug、ldo、lfunc、lgc、lmem、lobject、lstate；`lstring.c` → lprefix、lua、
  ldebug、ldo、lmem、lobject、lstate、lstring；`ltable.c` → lprefix、lua、
  ldebug、ldo、lgc、lmem、lobject、lstate、lstring、ltable、lvm；
  `ltm.c` → lprefix、lua、ldebug、ldo、lgc、lobject、lstate、lstring、ltable、ltm、lvm。
- **Memory**：`lmem.c` → lprefix、lua、ldebug、ldo、lgc、lmem、lobject、lstate；
  `lgc.c` → lprefix、lua、ldebug、ldo、lfunc、lgc、lmem、lobject、lstate、
  lstring、ltable、ltm。
- **Compiler**：`llex.c` → lprefix、lua、lctype、ldebug、ldo、lgc、llex、
  lobject、lparser、lstate、lstring、ltable、lzio；
  `lparser.c` → lprefix、lua、lcode、ldebug、ldo、lfunc、llex、lmem、
  lobject、lopcodes、lparser、lstate、lstring、ltable；
  `lcode.c` → lprefix、lua、lcode、ldebug、ldo、lgc、llex、lmem、lobject、
  lopcodes、lparser、lstring、ltable、lvm、lopnames；
  `ldump.c` → lprefix、lua、lapi、lgc、lobject、lstate、ltable、lundump；
  `lundump.c` → lprefix、lua、ldebug、ldo、lfunc、lmem、lobject、lstring、
  ltable、lundump、lzio；`lzio.c` → lprefix、lua、lapi、llimits、lmem、lstate、lzio。
- **VM**：`lvm.c` → lprefix、lua、lapi、ldebug、ldo、lfunc、lgc、lobject、
  lopcodes、lstate、lstring、ltable、ltm、lvm、ljumptab、lopnames；
  `ldo.c` → lprefix、lua、lapi、ldebug、ldo、lfunc、lgc、lmem、lobject、
  lopcodes、lparser、lstate、lstring、ltable、ltm、lundump、lvm、lzio；
  `ldebug.c` → lprefix、lua、lapi、lcode、ldebug、ldo、lfunc、lobject、
  lopcodes、lstate、lstring、ltable、ltm、lvm。
- **Stdlib**：全部 11 个库文件（含 `loadlib.c`、`linit.c`）都包含
  lprefix、lua、lauxlib、lualib、llimits。
- **Tools**：`lua.c` → lprefix、lua、lauxlib、lualib、llimits；
  `luac.c` → lprefix、lua、lauxlib、lapi、ldebug、lobject、lopcodes、
  lopnames、lstate、lundump。

## 4. 合法的相互依赖

Lua 运行时天然互联。以下双向关系是合法的，应记录而不是隐藏：

- `lvm` ↔ `ldo`：执行循环与调用/错误机制互相调用。
- `lgc` ↔ `lstring`/`ltable`：GC 遍历对象，对象创建触发 GC。
- `lcode` ↔ `lparser`：解析器调用代码生成器，代码生成器读解析状态。
- `lapi` ↔ `lstate`/`ldo`：API 操作栈与状态，调用经由 `ldo`。
- `compiler`（undump）→ `vm`（ldo 中调用 `luaU_undump`）。

实测说明：**头文件层面没有发现循环包含**；
相互依赖出现在实现（`.c`）层面。

## 5. 库与工具层的事实

- 标准库直接包含内部头 `llimits.h`（13 个库/工具 `.c` 文件），
  这与“标准库只依赖公开 API”的理想规则存在偏差。这是上游事实，
  迁移时需要显式处理（保留并记录，或逐步消除）。
- `loadlib.c` 同时承担模块系统与平台动态加载，映射到 `src/stdlib/package.c`
  后与 `src/platform/` 的职责边界需要决策。
- `luac.c` 依赖内部原型/指令结构；`lua.c` 不依赖核心内部头。

## 6. Leaves 目标依赖规则

- **公共 API**：可依赖 Core、VM、Memory、Compiler 与辅助实现；
  不得向普通 API 用户暴露私有运行时头文件。
- **Core**：可依赖内部配置、运行时类型、内存服务、选定的 VM 服务；
  不依赖命令行工具或应用层。
- **Memory**：可依赖对象定义、状态定义、对象遍历设施；
  必须保持 GC 不变量。
- **Compiler**：可依赖 Core 值、分配、字符串、函数原型、指令定义、错误报告；
  不依赖命令行参数处理。
- **VM**：可依赖状态、值、表、函数、元方法、指令定义、内存管理。
- **Stdlib**：优先公开与辅助 API；内部 API 仅在确有必要时使用。
- **Platform**：不得拥有语言语义；差异集中隔离。
- **Tools**：解释器尽量使用公开/辅助 API；编译器工具可以使用内部表示，
  但不得为了它而把内部符号暴露到共享库。

## 7. 迁移风险

1. `lzio.c` 映射到 `src/compiler/stream.c`，但 `lapi.c`、`ldo.c`、
   `llex.c`、`lundump.c`、`lua.c` 都依赖它 → 可能形成 API/VM → Compiler 的边。
2. `llimits.h` 映射到 `src/core/lv_limits.h`，而所有标准库都包含它 →
   Stdlib → Core 内部依赖。
3. `lprefix.h` 映射到 `src/core/prefix.h`，但它必须先于一切头文件被包含 →
   包含顺序与路径必须统一。
4. `loadlib.c` 的平台代码归属。
5. `luac.c` 对内部头文件的依赖必须保留，但共享库不得因此导出内部符号。

处理这些风险时需要架构决策记录，而不是静默接受。
