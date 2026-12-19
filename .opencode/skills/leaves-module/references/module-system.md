# Leaves Module System Reference

## Script Extensions

    .leaf
    .leafc

Source scripts use .leaf.

Compiled bytecode files use .leafc.

## Example Project

    project/
      main.leaf
      config.leaf
      modules/
        math.leaf
        network/
          init.leaf

## Script Loading

```lua
local config = require("config")
local mathutils = require("modules.math")
local network = require("modules.network")
```

## Example Module

```lua
local M = {}

function M.add(a, b)
  return a + b
end

return M
```

## Module Cache

Preserve reference behavior for:

```lua
local a = require("modules.math")
local b = require("modules.math")

assert(a == b)
```

Inspect behavior for modules returning nil or false.

Do not assume all successfully executed modules
return a table.

## Default Windows Search Paths

Suggested patterns:

    .\?.leaf
    .\?\init.leaf
    !\?.leaf
    !\?\init.leaf
    !\lib\?.leaf
    !\lib\?\init.leaf

Verify the actual expansion mechanism for the
executable directory marker.

## Default POSIX Search Paths

Suggested patterns:

    ./?.leaf
    ./?/init.leaf

Installed library locations should derive from
the configured installation directories.

## Environment Variables

    LEAVES_PATH
    LEAVES_CPATH
    LEAVES_INIT

Version-specific names must follow the Leaves
product version policy.

Preserve applicable default path expansion semantics
from the reference implementation.

## Bytecode Search Policy

Explicit execution:

    leaves main.leafc

Explicit loading:

```lua
local chunk = assert(loadfile("main.leafc"))
chunk()
```

Automatic bytecode module search is a separate decision.

If enabled, specify:

- Source precedence.
- Bytecode precedence.
- Handling of unsupported bytecode versions.
- Search failure behavior.
- Source and bytecode ambiguity.

## Package Compatibility

Preserve existing script-visible package facilities
where supported.

Inventory the actual reference package table and
searcher configuration.

Do not remove searchers merely to simplify implementation.

## Test Cases

- Module exists.
- Module does not exist.
- Nested directory module.
- Module returning a table.
- Module returning a function.
- Module returning no value.
- Module returning false.
- Module initialization error.
- Repeated require.
- Preloaded module.
- Environment path overrides.
- Paths containing spaces.
- Non-ASCII module paths where supported.
