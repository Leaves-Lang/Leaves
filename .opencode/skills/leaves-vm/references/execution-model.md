# VM Execution Model

## Conceptual Execution State

Inspect actual runtime structures representing:

- Active thread.
- Current call frame.
- Current function.
- Function prototype.
- Program counter.
- Stack base.
- Stack top.
- Register window.
- Constants.
- Open upvalues.
- Debug hook state.

## Execution Cycle

Conceptually:

    Fetch instruction
        |
        v
    Decode operands
        |
        v
    Execute operation
        |
        v
    Update runtime state
        |
        v
    Continue dispatch

Actual execution may include multiple specialized
control-flow paths.

## Register Model

Leaves inherits a register-based execution architecture.

Registers correspond to runtime stack locations
within function execution contexts.

Do not treat them as permanently stable C pointers.

## Register Lifetime

A cached register address may become invalid if:

- The stack is resized.
- Execution enters another function.
- A metamethod is invoked.
- Execution resumes after suspension.
- Runtime state is restored.

Inspect actual implementation before deciding which
operations invalidate a pointer.

## Call Frames

Review:

- Function location.
- Argument locations.
- Result locations.
- Saved program counter.
- Stack limits.
- Continuation data.
- Return expectations.
- Runtime flags.

Do not change frame fields without inspecting all
call and return paths.

## Function Calls

Distinguish:

- Script function calls.
- Native C function calls.
- Metamethod calls.
- Protected calls.
- Tail calls.
- Coroutine entry calls.

These paths may have different stack and error contracts.

## Multiple Returns

The number of results may depend on call context.

Preserve:

- Fixed result counts.
- Open result counts.
- Missing result adjustment.
- Extra result truncation.
- Vararg propagation.

## Error Boundaries

Runtime operations may transfer control non-locally.

Before a protected operation check:

- Saved program counter.
- Saved stack state.
- Active frame state.
- Pending cleanup.
- Required debug state.

## Debug Hooks

Hooks are observable behavior.

Preserve:

- Call events.
- Return events.
- Line events.
- Instruction count events.
- Tail-call-related behavior.

Inspect interactions between optimization and
instruction counting or source line transitions.

## Coroutine Execution

A yield may suspend execution before an operation
has returned through its ordinary C control flow.

Inspect continuation behavior and state restoration.

Do not assume all interpreter state remains available
in automatic local variables after resumption.
