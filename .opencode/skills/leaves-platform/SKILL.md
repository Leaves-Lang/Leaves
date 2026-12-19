---
name: leaves-platform
description: Use when touching platform-specific code (Windows, POSIX, macOS, iOS), feature-test macros, dynamic loading, terminal handling, or file system behavior.
---

# Leaves platform layer

## Where platform decisions live

- `src/lprefix.h`: feature-test macros before any include (`_XOPEN_SOURCE`, `_LARGEFILE_SOURCE`, `_FILE_OFFSET_BITS`, `_CRT_SECURE_NO_WARNINGS`).
- `src/luaconf.h`: platform switches (`LUA_USE_WINDOWS`, `LUA_USE_POSIX`, `LUA_USE_LINUX`, `LUA_USE_MACOSX`, `LUA_USE_IOS`, `LUA_USE_C89`, `LUA_USE_DLOPEN`, readline knobs).
- `src/loadlib.c`: dynamic library loading (`dlopen` vs `LoadLibrary`).
- `src/loslib.c`, `src/liolib.c`, `src/lua.c`: file system, terminal, readline.
- `reference/lua-5.5.1/src/` holds the upstream versions of all of these; diff against it when in doubt.

## Rules

- A platform difference is expressed once, via a macro, in a header. No scattered `#ifdef _WIN32` when `LUA_USE_WINDOWS` exists.
- Always keep the generic C path; the platform path is a feature or optimization, never the only path.
- New platform code compiles on at least Windows (MSVC/MinGW) and Linux (GCC/Clang) before merging. For macOS/iOS, read the code against POSIX assumptions instead of assuming.
- Never change feature-test macros casually: `_XOPEN_SOURCE` and `_FILE_OFFSET_BITS` affect the whole translation unit.
- Dynamic loading and terminal code degrade gracefully (no readline -> plain REPL; no `dlopen` -> clear error).
- Keep `LUA_USE_C89` semantics coherent until the compatibility path is deliberately removed (see leaves-c23).

## Verification

- [ ] Generic build (`make generic`).
- [ ] Windows build.
- [ ] Linux build with `LUA_USE_LINUX`.
- [ ] Loading a C module works on each platform (see leaves-module).
