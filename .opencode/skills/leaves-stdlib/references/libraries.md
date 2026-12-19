# Standard Library Reference

## Base

Review:

- Assertions.
- Error handling.
- Protected calls.
- Type inspection.
- Value conversion.
- Iteration.
- Metatable operations.
- Raw operations.
- Loading.
- Garbage collection interfaces.
- Warning facilities.

## Coroutine

Review:

- Creation.
- Resumption.
- Yielding.
- Status.
- Wrapping.
- Closing.
- Error propagation.
- Yieldability.

## Package

Review:

- Module searchers.
- Loaded module cache.
- Preloaded modules.
- Source loading.
- Native library loading.
- Search paths.
- Loader return values.

Use the leaves-module skill.

## String

Review:

- Length.
- Substrings.
- Byte conversion.
- Character construction.
- Repetition.
- Reversal.
- Pattern matching.
- Replacement.
- Formatting.
- Packing.
- Unpacking.
- Binary strings.
- Function dumping where supported.

Do not assume byte indexing represents Unicode
character indexing.

## UTF-8

Review:

- Code point conversion.
- Character encoding.
- Position calculations.
- Iteration.
- Invalid sequences.
- Strict and permissive behavior where supported.

Preserve actual Lua 5.5.1 behavior.

## Table

Review:

- Insertion.
- Removal.
- Sorting.
- Moving.
- Concatenation.
- Packing.
- Unpacking.
- Length and indexing behavior.

Do not replace the existing sorting implementation
without understanding comparator behavior.

## Math

Review:

- Trigonometric operations.
- Logarithms.
- Exponentiation.
- Rounding.
- Integer conversion.
- Numeric type inspection.
- Minimum and maximum.
- Random generation.
- Random initialization.
- Numeric constants.

Preserve configured numeric types.

## IO

Review:

- Opening and closing.
- Reading.
- Writing.
- Seeking.
- Buffering.
- File iteration.
- Temporary files.
- Standard streams.
- Binary mode.
- Error returns.

Inspect platform integration carefully.

## OS

Review:

- Time.
- Date.
- Clock.
- Environment access.
- File operations.
- Process interaction.
- Locale behavior.
- Platform differences.

Do not assume uniform behavior across operating systems.

## Debug

Review:

- Stack inspection.
- Function information.
- Local variables.
- Upvalues.
- Hooks.
- Registry access.
- Traceback formatting.

Debug interfaces expose implementation behavior.

Changes to compiler metadata and runtime call frames
may affect this library.

## Inventory Policy

The actual Lua 5.5.1 source and manual determine
the complete library inventory.

Create a project-specific function inventory before
declaring the standard library migration complete.
