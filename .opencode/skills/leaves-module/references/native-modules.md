# Leaves Native Modules

## Public Interface

Native modules use the Leaves public headers:

```c
#include <leaves/leaves.h>
#include <leaves/leavesaux.h>
```

Example target API:

```c
static int add (lv_State *L) {
  lv_Number a = lvL_checknumber(L, 1);
  lv_Number b = lvL_checknumber(L, 2);
  lv_pushnumber(L, a + b);
  return 1;
}

static const lvL_Reg functions[] = {
  {"add", add},
  {nullptr, nullptr}
};

LV_MODULE_API int lvopen_example (lv_State *L) {
  lvL_newlib(L, functions);
  return 1;
}
```

This example assumes the corresponding public APIs
and module export macro have been implemented.

Verify them before using the example as a build test.

## Script Usage

```lua
local example = require("example")

assert(example.add(2, 3) == 5)
```

## Windows

Native module example:

    example.dll

Exported entry point:

    lvopen_example

Use the appropriate export declaration.

Distinguish the runtime library API export macro
from the native module entry export macro.

Do not compile module entry points as DLL imports.

## Linux

Native module example:

    example.so

Use compatible shared object settings, symbol visibility,
and position-independent code.

## macOS

Use the supported loadable module configuration.

Do not assume that a normal shared library and a
loadable module have identical linking requirements.

## ABI Compatibility

Native modules must agree with the runtime on:

- Public API version.
- Integer representation.
- Floating-point representation.
- Pointer width.
- Calling convention.
- Relevant configuration macros.
- ABI-sensitive public declarations.

Avoid accidentally linking a second independent runtime
into a module intended to operate on the host runtime.

## CMake Module Targets

Consider CMake MODULE libraries when appropriate.

Example logical target:

    leaves_module_example

Set the output name to match the expected module name.

On platforms where CMake adds a library prefix,
configure the expected prefix deliberately.

## Native Library Lifetime

Native module code must remain available while referenced
by executable runtime callbacks or finalizers.

Follow the established package and registry ownership
mechanisms.

Do not unload native code solely because a local C
function returned.

## Error Reporting

Differentiate:

- Library not found.
- Library could not be loaded.
- Entry symbol not found.
- Incompatible module configuration.
- Module initialization failed.

Preserve useful native platform diagnostics.
