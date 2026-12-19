# Lua 5.5.1 → Leaves 文件迁移映射

## 1. 核对方法

- 来源：`reference/lua-5.5.1/src/` 实际文件清单。
- 映射：`.opencode/skills/leaves-migration/references/file-mapping.md`。
- 结果：参考源码共 **62 个源文件**（34 个 `.c`、27 个 `.h`、1 个 `.hpp`），
  映射表覆盖 **62/62**，无遗漏、无多余条目（程序化比对确认）。

迁移状态采用统一状态集：
`NOT_STARTED`、`ANALYZED`、`IMPORTED`、`RELOCATED`、`RENAMED`、
`MODERNIZED`、`VERIFIED`、`BLOCKED`。
当前所有文件均为 `NOT_STARTED`。

## 2. 公共头文件（5）

| Lua 文件    | Leaves 目标                   | 状态        |
| ----------- | ----------------------------- | ----------- |
| `lua.h`     | `include/leaves/leaves.h`     | NOT_STARTED |
| `luaconf.h` | `include/leaves/leavesconf.h` | NOT_STARTED |
| `lauxlib.h` | `include/leaves/leavesaux.h`  | NOT_STARTED |
| `lualib.h`  | `include/leaves/leaveslib.h`  | NOT_STARTED |
| `lua.hpp`   | `include/leaves/leaves.hpp`   | NOT_STARTED |

## 3. Core（16）

| Lua 文件     | Leaves 目标                 | 状态        |
| ------------ | --------------------------- | ----------- |
| `lobject.c`  | `src/core/object.c`         | NOT_STARTED |
| `lobject.h`  | `src/core/object.h`         | NOT_STARTED |
| `lstate.c`   | `src/core/state.c`          | NOT_STARTED |
| `lstate.h`   | `src/core/state.h`          | NOT_STARTED |
| `lfunc.c`    | `src/core/function.c`       | NOT_STARTED |
| `lfunc.h`    | `src/core/function.h`       | NOT_STARTED |
| `lstring.c`  | `src/core/lv_string.c`      | NOT_STARTED |
| `lstring.h`  | `src/core/lv_string.h`      | NOT_STARTED |
| `ltable.c`   | `src/core/table.c`          | NOT_STARTED |
| `ltable.h`   | `src/core/table.h`          | NOT_STARTED |
| `ltm.c`      | `src/core/metamethod.c`     | NOT_STARTED |
| `ltm.h`      | `src/core/metamethod.h`     | NOT_STARTED |
| `llimits.h`  | `src/core/lv_limits.h`      | NOT_STARTED |
| `lprefix.h`  | `src/core/prefix.h`         | NOT_STARTED |
| `lctype.c`   | `src/core/charclass.c`      | NOT_STARTED |
| `lctype.h`   | `src/core/charclass.h`      | NOT_STARTED |

## 4. Memory（4）

| Lua 文件  | Leaves 目标               | 状态        |
| --------- | ------------------------- | ----------- |
| `lmem.c`  | `src/memory/allocator.c`  | NOT_STARTED |
| `lmem.h`  | `src/memory/allocator.h`  | NOT_STARTED |
| `lgc.c`   | `src/memory/gc.c`         | NOT_STARTED |
| `lgc.h`   | `src/memory/gc.h`         | NOT_STARTED |

## 5. Compiler（14）

| Lua 文件      | Leaves 目标                | 状态        |
| ------------- | -------------------------- | ----------- |
| `llex.c`      | `src/compiler/lexer.c`     | NOT_STARTED |
| `llex.h`      | `src/compiler/lexer.h`     | NOT_STARTED |
| `lparser.c`   | `src/compiler/parser.c`    | NOT_STARTED |
| `lparser.h`   | `src/compiler/parser.h`    | NOT_STARTED |
| `lcode.c`     | `src/compiler/codegen.c`   | NOT_STARTED |
| `lcode.h`     | `src/compiler/codegen.h`   | NOT_STARTED |
| `lopcodes.c`  | `src/compiler/opcode.c`    | NOT_STARTED |
| `lopcodes.h`  | `src/compiler/opcode.h`    | NOT_STARTED |
| `lopnames.h`  | `src/compiler/opnames.h`   | NOT_STARTED |
| `ldump.c`     | `src/compiler/dump.c`      | NOT_STARTED |
| `lundump.c`   | `src/compiler/undump.c`    | NOT_STARTED |
| `lundump.h`   | `src/compiler/undump.h`    | NOT_STARTED |
| `lzio.c`      | `src/compiler/stream.c`    | NOT_STARTED |
| `lzio.h`      | `src/compiler/stream.h`    | NOT_STARTED |

## 6. Virtual Machine（7）

| Lua 文件     | Leaves 目标             | 状态        |
| ------------ | ----------------------- | ----------- |
| `lvm.c`      | `src/vm/vm.c`           | NOT_STARTED |
| `lvm.h`      | `src/vm/vm.h`           | NOT_STARTED |
| `ldo.c`      | `src/vm/execution.c`    | NOT_STARTED |
| `ldo.h`      | `src/vm/execution.h`    | NOT_STARTED |
| `ldebug.c`   | `src/vm/debug.c`        | NOT_STARTED |
| `ldebug.h`   | `src/vm/debug.h`        | NOT_STARTED |
| `ljumptab.h` | `src/vm/jumptable.h`    | NOT_STARTED |

## 7. API（3）

| Lua 文件   | Leaves 目标            | 状态        |
| ---------- | ---------------------- | ----------- |
| `lapi.c`   | `src/api/api.c`        | NOT_STARTED |
| `lapi.h`   | `src/api/api.h`        | NOT_STARTED |
| `lauxlib.c`| `src/api/auxiliary.c`  | NOT_STARTED |

## 8. Standard Library（11）

| Lua 文件     | Leaves 目标                | 状态        |
| ------------ | -------------------------- | ----------- |
| `lbaselib.c` | `src/stdlib/base.c`        | NOT_STARTED |
| `lcorolib.c` | `src/stdlib/coroutine.c`   | NOT_STARTED |
| `ldblib.c`   | `src/stdlib/debuglib.c`    | NOT_STARTED |
| `liolib.c`   | `src/stdlib/io.c`          | NOT_STARTED |
| `lmathlib.c` | `src/stdlib/mathlib.c`     | NOT_STARTED |
| `loadlib.c`  | `src/stdlib/package.c`     | NOT_STARTED |
| `loslib.c`   | `src/stdlib/os.c`          | NOT_STARTED |
| `lstrlib.c`  | `src/stdlib/stringlib.c`   | NOT_STARTED |
| `ltablib.c`  | `src/stdlib/tablelib.c`    | NOT_STARTED |
| `lutf8lib.c` | `src/stdlib/utf8.c`        | NOT_STARTED |
| `linit.c`    | `src/stdlib/init.c`        | NOT_STARTED |

## 9. Tools（2）

| Lua 文件 | Leaves 目标              | 状态        |
| -------- | ------------------------ | ----------- |
| `lua.c`  | `tools/leaves/main.c`    | NOT_STARTED |
| `luac.c` | `tools/leavesc/main.c`   | NOT_STARTED |

## 10. 核对发现的问题

1. **`include/leaves/leaves.hpp` 缺失于目录骨架**：映射表包含 `lua.hpp`，
   但当前 `include/leaves/` 只有 5 个头文件，没有 `.hpp`。
   需要决定是否支持 C++ 头文件。
2. **`lprefix.h` 的位置**：映射到 `src/core/prefix.h`，
   但它必须先于一切头文件被包含；公共配置头是 `leavesconf.h`。
   两者的职责边界需要明确。
3. **`lzio` 的归属**：映射到 `src/compiler/stream.*`，
   但 API（`lapi.c`）、VM（`ldo.c`）、词法（`llex.c`）、
   `lundump.c` 与 `lua.c` 都直接或间接使用它，
   可能形成 API/VM → Compiler 的依赖边。
4. **`loadlib.c` 的归属**：映射到 `src/stdlib/package.c`，
   但其中包含平台动态加载代码；与 `src/platform/` 的边界尚未决策。
5. **`llimits.h` 的广泛依赖**：映射到 `src/core/lv_limits.h`，
   但全部 11 个标准库文件与工具都包含它，
   形成 Stdlib → Core 内部依赖。
6. **`luac.c` 的内部依赖**：依赖 `lapi.h`、`lobject.h`、`lopcodes.h`、
   `lopnames.h`、`lstate.h`、`lundump.h`、`ldebug.h`；
   共享库构建时不得为了该工具而导出内部符号。
7. **`lapi.h` 是内部头**：放在 `src/api/` 中时必须确保不会进入安装的
   公共 include 目录。
8. **文档未映射**：`reference/lua-5.5.1/doc/`（manual.html、readme.html、
   man 页、CSS、logo）不在源码映射表中；文档迁移需要单独规划。
9. **构建文件不迁移**：参考 Makefile 由 CMake 替换（Phase 02），
   不属于文件迁移。
10. **未来标准库头文件的重名风险**：如果为标准库建立头文件，
    必须避免 `math.h`、`string.h`、`io.h`、`os.h`、`table.h` 等标准名。

## 11. 备注

`docs/development/FILE_MAPPING.md` 是早期空占位文件，
本文件是迁移映射的正式位置；两者需要合并（见 KNOWN_ISSUES）。
