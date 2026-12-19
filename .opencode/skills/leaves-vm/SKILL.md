---
name: leaves-vm
description: Analyze, implement, refactor, and optimize the Leaves register-based virtual machine, opcode execution, instruction decoding, interpreter dispatch, call frames, numeric semantics, metamethods, coroutines, and runtime control flow.
---

# Leaves Virtual Machine

## Objective

Maintain a compact and efficient virtual machine
derived from Lua 5.5.1.

Preserve execution semantics while modernizing
implementation details using C23.

## References

Read applicable references:

- references/execution-model.md
- references/instruction-dispatch.md
- references/numeric-semantics.md

Use related skills:

- leaves-compiler
- leaves-memory
- leaves-c23
- leaves-testing
- leaves-performance
- leaves-review

## Initial Inspection

Inspect the actual implementation of:

- Instruction representation.
- Opcode definitions.
- Instruction fetch.
- Dispatch logic.
- Register access.
- Runtime stack.
- Call frames.
- Function execution.
- Protected execution.
- Arithmetic helpers.
- Metamethod calls.
- Coroutine handling.
- Debug hooks.

Compare with original Lua 5.5.1 when needed.

## Mandatory Execution Invariants

Preserve:

- Instruction semantics.
- Program counter progression.
- Register indexing.
- Operand interpretation.
- Stack frame state.
- Function argument handling.
- Multiple return values.
- Varargs.
- Tail calls.
- Metamethod execution.
- Coroutine behavior.
- Error propagation.
- Debug hooks.
- Garbage collection interaction.

## Instruction Representation

Do not change without approval:

- Opcode numbering.
- Instruction width.
- Operand positions.
- Operand widths.
- Signed field interpretation.
- Jump offset representation.
- Instruction sequencing requirements.
- Binary serialization.

Use static_assert for verified compile-time constraints.

## Interpreter Loop

Preserve supported dispatch strategies.

Inspect:

- Switch dispatch.
- Computed goto when available.
- Dispatch tables.
- Instruction fetch macros.
- Handler-local control flow.
- Protected operation boundaries.
- Hook execution.

Do not replace control-flow macros mechanically
with inline functions.

## Register Access

Before caching a register or stack pointer determine:

- Whether an operation may allocate.
- Whether stack growth may occur.
- Whether a metamethod may run.
- Whether Lua-level code may execute.
- Whether execution may yield.
- Whether an error may be raised.
- Whether the active frame may change.

Restore cached runtime state using established mechanisms.

## Arithmetic

Preserve distinctions between:

- Script integer arithmetic.
- Script floating-point arithmetic.
- C implementation arithmetic.
- Runtime numeric conversion.
- Metamethod-based arithmetic.

Do not substitute ordinary C arithmetic for established
runtime helpers without demonstrating equivalence.

## Metamethods

Preserve:

- Operand selection.
- Lookup order.
- Fallback conditions.
- Argument ordering.
- Result placement.
- Error behavior.
- Yield behavior when permitted.

Do not bypass metamethod dispatch for unsupported operands.

## Calls and Returns

Inspect:

- Argument preparation.
- Register windows.
- Frame creation.
- Function type checks.
- C function invocation.
- Script function invocation.
- Tail-call handling.
- Result adjustment.
- Upvalue closing.
- Stack restoration.

Preserve all existing execution paths.

## Coroutines

Preserve:

- Suspension.
- Resumption.
- Continuations.
- Yield restrictions.
- Protected execution state.
- Error propagation.
- Coroutine closing semantics.

Do not assume execution always returns through
the same C call stack.

## Optimizations

Potential candidates:

- Redundant instruction field extraction.
- Proven redundant type tests.
- Redundant temporary assignments.
- Improved inline accessors.
- Reduced unnecessary loads.
- Measured dispatch improvements.
- Better organization of cold paths.

Require profiling and benchmarks for hot-path changes.

Avoid:

- Speculative branch hints.
- Unverified manual loop unrolling.
- Unsafe aliasing assumptions.
- Unnecessary volatile qualifiers.
- Unsafe floating-point transformations.
- Removing required runtime checks.

## Refactoring Scope

Refactor one coherent opcode family or execution
mechanism at a time.

Do not rewrite the entire interpreter loop in one task.

When changing opcode execution, inspect the compiler
that emits the affected instructions.

## Verification

Test:

- Arithmetic.
- Comparison.
- Branches.
- Loops.
- Tables.
- Function calls.
- Tail calls.
- Multiple results.
- Closures.
- Varargs.
- Metamethods.
- Coroutines.
- Debug hooks.
- Error handling.
- Bytecode execution.

Compare candidate execution with Lua 5.5.1 reference
behavior for compatible scripts.

## Completion Report

Report:

- Affected opcode families.
- Runtime invariants.
- Execution changes.
- Compiler interactions.
- Bytecode implications.
- Correctness verification.
- Performance measurements.
- Remaining uncertainties.
