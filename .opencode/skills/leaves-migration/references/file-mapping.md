# Lua 5.5.1 to Leaves File Mapping

This document defines intended destination paths.

Verify the actual upstream source tree before migration.

Do not assume this list is exhaustive.

## Public Headers

| Lua       | Leaves                      |
| --------- | --------------------------- |
| lua.h     | include/leaves/leaves.h     |
| luaconf.h | include/leaves/leavesconf.h |
| lauxlib.h | include/leaves/leavesaux.h  |
| lualib.h  | include/leaves/leaveslib.h  |
| lua.hpp   | include/leaves/leaves.hpp   |

## Core

| Lua       | Leaves                |
| --------- | --------------------- |
| lobject.c | src/core/object.c     |
| lobject.h | src/core/object.h     |
| lstate.c  | src/core/state.c      |
| lstate.h  | src/core/state.h      |
| lfunc.c   | src/core/function.c   |
| lfunc.h   | src/core/function.h   |
| lstring.c | src/core/lv_string.c  |
| lstring.h | src/core/lv_string.h  |
| ltable.c  | src/core/table.c      |
| ltable.h  | src/core/table.h      |
| ltm.c     | src/core/metamethod.c |
| ltm.h     | src/core/metamethod.h |
| llimits.h | src/core/lv_limits.h  |
| lprefix.h | src/core/prefix.h     |
| lctype.c  | src/core/charclass.c  |
| lctype.h  | src/core/charclass.h  |

## Memory

| Lua    | Leaves                 |
| ------ | ---------------------- |
| lmem.c | src/memory/allocator.c |
| lmem.h | src/memory/allocator.h |
| lgc.c  | src/memory/gc.c        |
| lgc.h  | src/memory/gc.h        |

## Compiler

| Lua        | Leaves                 |
| ---------- | ---------------------- |
| llex.c     | src/compiler/lexer.c   |
| llex.h     | src/compiler/lexer.h   |
| lparser.c  | src/compiler/parser.c  |
| lparser.h  | src/compiler/parser.h  |
| lcode.c    | src/compiler/codegen.c |
| lcode.h    | src/compiler/codegen.h |
| lopcodes.c | src/compiler/opcode.c  |
| lopcodes.h | src/compiler/opcode.h  |
| lopnames.h | src/compiler/opnames.h |
| ldump.c    | src/compiler/dump.c    |
| lundump.c  | src/compiler/undump.c  |
| lundump.h  | src/compiler/undump.h  |
| lzio.c     | src/compiler/stream.c  |
| lzio.h     | src/compiler/stream.h  |

## Virtual Machine

| Lua        | Leaves             |
| ---------- | ------------------ |
| lvm.c      | src/vm/vm.c        |
| lvm.h      | src/vm/vm.h        |
| ldo.c      | src/vm/execution.c |
| ldo.h      | src/vm/execution.h |
| ldebug.c   | src/vm/debug.c     |
| ldebug.h   | src/vm/debug.h     |
| ljumptab.h | src/vm/jumptable.h |

## API

| Lua       | Leaves              |
| --------- | ------------------- |
| lapi.c    | src/api/api.c       |
| lapi.h    | src/api/api.h       |
| lauxlib.c | src/api/auxiliary.c |

## Standard Library

| Lua        | Leaves                 |
| ---------- | ---------------------- |
| lbaselib.c | src/stdlib/base.c      |
| lcorolib.c | src/stdlib/coroutine.c |
| ldblib.c   | src/stdlib/debuglib.c  |
| liolib.c   | src/stdlib/io.c        |
| lmathlib.c | src/stdlib/mathlib.c   |
| loadlib.c  | src/stdlib/package.c   |
| loslib.c   | src/stdlib/os.c        |
| lstrlib.c  | src/stdlib/stringlib.c |
| ltablib.c  | src/stdlib/tablelib.c  |
| lutf8lib.c | src/stdlib/utf8.c      |
| linit.c    | src/stdlib/init.c      |

## Tools

| Lua    | Leaves               |
| ------ | -------------------- |
| lua.c  | tools/leaves/main.c  |
| luac.c | tools/leavesc/main.c |

## Migration Rules

- Preserve file history where practical.
- Do not overwrite unrelated destination files.
- Update all includes.
- Update source manifests.
- Update generated file dependencies.
- Preserve required comments.
- Preserve license notices.
- Record any additional upstream files discovered.

## Header Collision Rules

Avoid internal header filenames that collide with:

- string.h
- limits.h
- stdlib.h
- math.h
- stdio.h
- ctype.h
- time.h
- assert.h
- stdint.h
- stddef.h
- stdbool.h
- threads.h

Prefer qualified internal include paths.

Example:

    #include "core/object.h"
    #include "core/lv_string.h"
    #include "memory/gc.h"
    #include "vm/vm.h"
