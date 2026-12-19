# Code Generation Reference

## Primary Goals

- Generate correct instructions.
- Minimize unnecessary temporaries.
- Preserve evaluation semantics.
- Maintain compact function prototypes.
- Preserve debug metadata.
- Respect register and operand limits.

## Expression Representation

Inspect the actual expression descriptor implementation.

Identify representations for:

- Constants.
- Local variables.
- Upvalues.
- Indexed values.
- Function calls.
- Vararg expressions.
- Register values.
- Conditional expressions.

Do not assume every expression immediately occupies
a VM register.

## Registers

Track:

- Active local variables.
- Reserved registers.
- Temporary registers.
- Function arguments.
- Function results.
- Maximum stack requirements.

Register allocation must remain consistent with
instruction generation and runtime execution.

## Multiple Assignment

```lua
local a, b = 1, 2

a, b = b, a

assert(a == 2)
assert(b == 1)
```

Do not allow early register reuse to overwrite a
still-required source value.

## Multiple Return Values

```lua
local function values()
  return 1, 2, 3
end

local a, b, c = values()
local x = values()

assert(a == 1)
assert(b == 2)
assert(c == 3)
assert(x == 1)
```

Preserve context-dependent result adjustment.

## Short-Circuit Evaluation

```lua
local count = 0

local function sideeffect()
  count = count + 1
  return true
end

local a = false and sideeffect()
local b = true or sideeffect()

assert(count == 0)
```

Do not replace conditional evaluation with eager execution.

## Jump Patching

Inspect:

- Pending jump lists.
- Conditional jump generation.
- Loop entry and exit.
- Break statements.
- Label resolution.
- Scope exit requirements.
- Upvalue closing requirements.

Ensure every generated jump target is valid.

## Constant Folding

Potential candidates:

- Literal arithmetic.
- Constant bitwise operations.
- Safe constant comparisons.

Review all folding candidates for:

- Integer wraparound.
- Division behavior.
- Floating-point rounding.
- Negative zero.
- NaN.
- Runtime errors.
- Metamethod dispatch.
- Version-specific semantics.

Do not introduce arbitrary C constant evaluation
as a substitute for script semantics.

## Debug Metadata

Preserve:

- Line information.
- Source descriptions.
- Local variable names.
- Local variable ranges.
- Upvalue names.
- Function boundaries.

Debug metadata is observable through debugging APIs.

## Verification

Compare:

- Execution results.
- Runtime errors.
- Generated instruction listings.
- Register usage.
- Prototype size.
- Compiled chunk size.

Identical instruction sequences are not always required
when an optimization preserves observable semantics.
