---
name: leaves-naming
description: Apply and validate Leaves naming conventions when migrating Lua identifiers, public APIs, internal symbols, macros, file names, environment variables, module entry points, command-line tools, and product branding.
---

# Leaves Naming

## Objective

Establish a consistent Leaves identity while preserving
the original Lua source naming philosophy.

Use concise identifiers and established subsystem prefixes.

## References

Read:

- references/naming-conventions.md

For file relocation also use the leaves-migration skill.

## Naming Principles

- Preserve the original Lua naming style.
- Replace Lua-specific namespaces with Leaves namespaces.
- Keep public API names concise.
- Keep internal subsystem prefixes recognizable.
- Do not introduce unnecessary verbosity.
- Avoid creating inconsistent naming conventions.

## Identifier Categories

Classify each occurrence before replacing it.

### Public API

Examples:

- lua_gettop -> lv_gettop
- lua_settop -> lv_settop
- lua_State -> lv_State

### Auxiliary API

Examples:

- luaL_newstate -> lvL_newstate
- luaL_Reg -> lvL_Reg

### Internal API

Examples:

- luaV_execute -> lvV_execute
- luaC_step -> lvC_step
- luaH_get -> lvH_get

### Native Modules

Examples:

- luaopen_math -> lvopen_math
- luaopen_string -> lvopen_string

### Public Macros

Examples:

- LUA_OK -> LV_OK
- LUA_VERSION -> LV_VERSION
- LUA_API -> LV_API

### Product Identity

Examples:

- Lua interpreter -> Leaves interpreter
- lua.exe -> leaves.exe
- luac.exe -> leavesc.exe

### Environment Variables

Examples:

- LUA_PATH -> LEAVES_PATH
- LUA_CPATH -> LEAVES_CPATH
- LUA_INIT -> LEAVES_INIT

## Preserve Internal Names

Do not rename established unbranded internal types
without an explicit reason.

Examples:

- TValue
- GCObject
- TString
- Table
- Node
- Proto
- Closure
- UpVal
- CallInfo
- StkId
- Instruction

Do not prefix every local variable with lv\_.

## Safe Renaming Procedure

1. Inventory existing identifiers.
2. Classify identifier categories.
3. Create an explicit mapping.
4. Check target identifier collisions.
5. Rename declarations and definitions.
6. Update all affected references.
7. Update macro expansion and token-pasting cases.
8. Update build configuration.
9. Update native module exports.
10. Update applicable tests.
11. Review remaining Lua references.
12. Compile and verify.

Prefer syntax-aware renaming when available.

Use carefully scoped text replacements only when
the affected language constructs are understood.

## Forbidden Replacement Patterns

Never perform a global case-insensitive replacement of:

    lua -> lv

Never blindly replace every occurrence of:

- Lua
- LUA
- lua
- luac

These strings may occur in:

- License notices.
- Historical comments.
- Upstream references.
- Compatibility tests.
- Embedded source examples.
- External documentation links.
- User-facing compatibility descriptions.
- Larger unrelated identifiers.

## Special Cases

Review separately:

- Token concatenation.
- Stringification.
- Header include guards.
- Internal linker symbols.
- DLL export definitions.
- Dynamic symbol lookup strings.
- Compiler definitions.
- CMake target names.
- Version macros.
- Runtime version strings.
- Bytecode signatures.
- Default search paths.

## User-visible Identity

Use Leaves branding for:

- Interpreter banners.
- Version output.
- New diagnostics identifying the implementation.
- Default module paths.
- Standalone tool names.
- Generated project documentation.

Preserve upstream attribution and historical references.

## Verification

After renaming:

- Compile all affected targets.
- Check unresolved symbols.
- Inspect exported symbols when possible.
- Compile a representative embedding application.
- Verify native module loading when applicable.
- Search for unexpected remaining Lua identifiers.
- Classify remaining occurrences.

## Completion Report

Report:

- Renaming categories.
- Number of affected files when measured.
- Important symbol mappings.
- Remaining upstream identifiers.
- Intentional exceptions.
- Compilation results.
- Compatibility implications.
