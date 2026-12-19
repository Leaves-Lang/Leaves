# Leaves Naming Conventions

## Product

| Purpose            | Name     |
| ------------------ | -------- |
| Product            | Leaves   |
| Lowercase name     | leaves   |
| Interpreter        | leaves   |
| Compiler           | leavesc  |
| Source extension   | .leaf    |
| Bytecode extension | .leafc   |
| Shared library     | leaves   |
| Build prefix       | LEAVES\_ |

## Public Types

| Lua              | Leaves          |
| ---------------- | --------------- |
| lua_State        | lv_State        |
| lua_Integer      | lv_Integer      |
| lua_Unsigned     | lv_Unsigned     |
| lua_Number       | lv_Number       |
| lua_CFunction    | lv_CFunction    |
| lua_KFunction    | lv_KFunction    |
| lua_KContext     | lv_KContext     |
| lua_Reader       | lv_Reader       |
| lua_Writer       | lv_Writer       |
| lua_Alloc        | lv_Alloc        |
| lua_Debug        | lv_Debug        |
| lua_Hook         | lv_Hook         |
| lua_WarnFunction | lv_WarnFunction |
| luaL_Reg         | lvL_Reg         |
| luaL_Buffer      | lvL_Buffer      |
| luaL_Stream      | lvL_Stream      |

## Prefixes

| Category        | Lua              | Leaves    |
| --------------- | ---------------- | --------- |
| Public API      | lua\_            | lv\_      |
| Auxiliary API   | luaL\_           | lvL\_     |
| Module entry    | luaopen\_        | lvopen\_  |
| Public macro    | LUA\_            | LV\_      |
| Auxiliary macro | LUAL\_           | LVL\_     |
| Library API     | LUALIB_API       | LVLIB_API |
| Internal API    | LUAI\_           | LVI\_     |
| Build options   | project-specific | LEAVES\_  |

## Internal Prefixes

| Subsystem         | Prefix |
| ----------------- | ------ |
| API               | lvA\_  |
| Garbage Collector | lvC\_  |
| Execution         | lvD\_  |
| Functions         | lvF\_  |
| Debug             | lvG\_  |
| Tables            | lvH\_  |
| Code Generation   | lvK\_  |
| Memory            | lvM\_  |
| Objects           | lvO\_  |
| Opcodes           | lvP\_  |
| Strings           | lvS\_  |
| Metamethods       | lvT\_  |
| Binary Chunks     | lvU\_  |
| Virtual Machine   | lvV\_  |
| Lexer             | lvX\_  |
| Parser            | lvY\_  |
| Input Stream      | lvZ\_  |

For additional existing subsystem prefixes, preserve
their original role and replace the Lua namespace only.

## API Examples

    lv_gettop()
    lv_settop()
    lv_pushinteger()
    lv_pushnumber()
    lv_pushstring()
    lv_tostring()
    lv_getglobal()
    lv_setglobal()
    lv_pcall()
    lv_close()

    lvL_newstate()
    lvL_openlibs()
    lvL_loadfile()
    lvL_dofile()

## Macro Examples

    LV_OK
    LV_YIELD
    LV_ERRRUN
    LV_ERRSYNTAX
    LV_ERRMEM
    LV_ERRERR

    LV_TNIL
    LV_TBOOLEAN
    LV_TNUMBER
    LV_TSTRING
    LV_TTABLE
    LV_TFUNCTION
    LV_TUSERDATA
    LV_TTHREAD

    LV_VERSION
    LV_VERSION_NUM
    LV_VERSION_MAJOR
    LV_VERSION_MINOR

## Environment Variables

    LEAVES_PATH
    LEAVES_CPATH
    LEAVES_INIT

Version-specific environment variables must use the
Leaves version policy rather than the upstream Lua version.

## Library Artifacts

Windows with MSVC-compatible ABI:

    leaves.dll
    leaves.lib
    leaves_static.lib
    leaves.exe
    leavesc.exe

Linux:

    libleaves.so
    libleaves.a
    leaves
    leavesc

macOS:

    libleaves.dylib
    libleaves.a
    leaves
    leavesc

## Internal Variables

Preserve familiar Lua conventions:

    L
    G
    g
    o
    obj
    t
    h
    ci
    pc
    ra
    rb
    rc
    ls
    fs

Do not rename conventional local variables merely
to expand abbreviations.

## Header Guards

New header guards should use an unreserved project prefix.

Examples:

    LEAVES_H
    LEAVES_AUX_H
    LEAVES_CORE_OBJECT_H
    LEAVES_VM_VM_H
    LEAVES_MEMORY_GC_H

Avoid identifiers reserved by the C implementation.

## Branding Exceptions

Preserve Lua references in:

- Original license notices.
- Original author attribution.
- Upstream source references.
- Compatibility documentation.
- Reference implementation paths.
- Differential testing fixtures.

## Bytecode Identity

Proposed default:

    #define LV_SIGNATURE "\x1b" "LVS"

This signature is a project proposal until adopted
in the bytecode specification.

Do not change binary layout merely to rename the signature.
