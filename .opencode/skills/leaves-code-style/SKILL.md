---
name: leaves-code-style
description: Apply and review the original Lua source code style in Leaves C23 implementation files. Use when writing C source, editing headers, formatting functions, naming local variables, writing comments, or reviewing code consistency.
---

# Leaves Source Code Style

## Objective

Preserve the recognizable coding style of the original
Lua implementation while using modern C23 features.

New code should look like a natural continuation
of the existing Leaves implementation.

## References

Read:

- references/style-guide.md

Inspect nearby source code before making formatting
or stylistic decisions.

## General Formatting

- Use two spaces for indentation.
- Do not use tabs for source indentation.
- Use UTF-8 source encoding.
- Prefer consistent LF line endings.
- Avoid trailing whitespace.
- Keep lines reasonably short.
- Preserve meaningful visual grouping.
- Use spaces around binary operators.
- Keep unary operators adjacent to operands.

Do not reformat unrelated source code.

## Function Style

Preserve the Lua distinction between function definitions
and function calls.

Definitions:

    static int example (int value) {

Calls:

    example(value);

Use a space before the opening parenthesis in function
definitions and ordinary prototypes following existing style.

Do not insert a space between a function name and its
argument list in calls.

## Naming Style

Use existing Lua conventions:

- Short names for conventional local variables.
- Established subsystem prefixes.
- Concise lowercase helper functions.
- Uppercase constants.
- Existing internal structure names.

Avoid introducing verbose enterprise-style identifiers.

Do not convert all function names to snake_case.

## Variable Declarations

Prefer explicit types.

Use declarations close to their meaningful context
when this improves clarity.

Preserve existing declaration grouping when it aids
readability.

Avoid moving declarations across:

- goto labels.
- Conditional initialization.
- Non-local control flow.
- Resource acquisition boundaries.

## Braces

Follow existing Lua control-flow style.

Single statements may omit braces when:

- The existing local style does so.
- The control flow is unambiguous.
- The change does not introduce misleading indentation.

Use braces for multi-statement blocks.

Avoid unnecessary nested blocks.

## Comments

Use English comments.

Prefer Lua-style block comments.

Explain:

- Invariants.
- Non-obvious control flow.
- Allocation boundaries.
- GC requirements.
- Numeric assumptions.
- Platform-specific workarounds.
- Reasons for intentional complexity.

Avoid comments that merely repeat source code.

Preserve meaningful upstream comments.

Do not delete historical or copyright comments
during modernization.

## Macros

Preserve readable macro formatting.

Use parentheses appropriately.

Avoid introducing macros for operations that are clearer
as ordinary functions.

Do not unnecessarily expand heavily optimized macros
into verbose abstractions.

## Error Messages

Use clear English diagnostic messages.

Preserve established Lua error wording when required
for scripting compatibility.

Change branding references only when appropriate.

## Formatting Tools

Do not run clang-format across the entire repository
unless explicitly requested.

The original Lua style may not be represented exactly
by every clang-format version.

Inspect formatter output before applying it broadly.

## Review Checklist

- Correct indentation.
- Consistent function style.
- Appropriate local names.
- English comments.
- Preserved meaningful comments.
- No unrelated formatting changes.
- No unnecessary verbosity.
- No accidental behavior changes.

## Completion

When reviewing style, distinguish:

- Actual consistency problems.
- Optional improvements.
- Intentional Lua conventions.
- Formatting tool limitations.
