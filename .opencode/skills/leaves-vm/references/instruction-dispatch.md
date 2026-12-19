# Instruction Dispatch Reference

## Dispatch Strategies

Possible implementation strategies include:

- Standard C switch dispatch.
- Compiler-supported computed goto dispatch.

Inspect actual upstream and Leaves configurations.

Computed goto is not standard ISO C23.

Keep it optional when retained.

## Portable Implementation

Maintain a standard C execution path for required
target platforms.

Do not require GNU language extensions merely
to compile the interpreter.

## Instruction Inventory

Before modifying opcode handling create or inspect
an instruction inventory.

Recommended fields:

| Opcode | Format | Inputs | Outputs | Effects |
|---|---|---|---|---|

Also record:

- Register operands.
- Constant operands.
- Immediate operands.
- Jump behavior.
- Metamethod fallback.
- Allocation behavior.
- Error behavior.
- Following instruction requirements.

Use actual Lua 5.5.1 definitions.

## Opcode Families

Classify the actual instruction set into groups:

- Register movement.
- Constant loading.
- Upvalue access.
- Table access.
- Arithmetic.
- Bitwise operations.
- Comparisons.
- Conditional execution.
- Jumps.
- Calls.
- Returns.
- Loops.
- Closures.
- Varargs.
- Special execution operations.

Do not assume an exact opcode inventory from
an earlier Lua release.

## Instruction Decoding

Check:

- Mask construction.
- Shift counts.
- Operand widths.
- Signed offsets.
- Unsigned field extraction.
- Integer promotions.
- Maximum representable values.
- Encoding and decoding symmetry.

Prefer unsigned operations for raw bit manipulation
when consistent with the existing representation.

## Control-flow Macros

Macros may intentionally depend on:

- Interpreter-local variables.
- Local labels.
- break.
- continue.
- goto.
- return.
- Dispatch-specific control flow.

Such macros are not ordinary function replacements.

## Handler Refactoring

For each changed handler:

1. Identify emitted instruction forms.
2. Identify input registers.
3. Identify output registers.
4. Identify fallback paths.
5. Identify possible runtime calls.
6. Identify required state restoration.
7. Compare reference execution.
8. Measure performance when relevant.

## Performance Review

Inspect:

- Generated assembly.
- Unintended function calls.
- Duplicate operand loads.
- Additional branches.
- Increased code size.
- Instruction cache effects.
- Register pressure.

Do not assume fewer C statements mean faster execution.
