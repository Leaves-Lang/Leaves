---
name: leaves-stdlib
description: Implement, migrate, and modernize the Leaves standard libraries and auxiliary API while preserving Lua 5.5.1 script-visible behavior, function contracts, argument handling, return values, errors, binary strings, and platform semantics.
---

# Leaves Standard Library

## Objective

Preserve the functionality and observable behavior
of Lua 5.5.1 standard libraries while migrating their
implementation to Leaves naming and C23 conventions.

## References

Read as needed:

- references/libraries.md
- references/compatibility.md

Use related skills:

- leaves-c23
- leaves-code-style
- leaves-platform
- leaves-module
- leaves-testing

## Library Inventory

Inspect the actual Lua 5.5.1 library registration
and source tree.

Identify:

- Base library.
- Coroutine library.
- Package library.
- String library.
- UTF-8 library.
- Table library.
- Math library.
- IO library.
- OS library.
- Debug library.
- Any additional version-specific facilities.

Do not assume the inventory from older Lua releases
is complete.

## Compatibility Requirements

Preserve:

- Script-visible function names.
- Argument interpretation.
- Optional arguments.
- Default values.
- Return value counts.
- Error behavior.
- Type conversions.
- Metamethod interactions.
- Side effects.
- Resource lifetime.
- Platform-dependent behavior where applicable.

Do not rename script-visible standard library functions
solely because the implementation is named Leaves.

## Public Script Interface

Preserve familiar script expressions:

    print(...)
    type(...)
    pairs(...)
    ipairs(...)
    require(...)
    string.sub(...)
    table.insert(...)
    math.floor(...)
    io.open(...)
    coroutine.create(...)

Update product branding and module search configuration
only where explicitly intended.

## Auxiliary Library

Preserve established auxiliary API contracts.

Inspect:

- Argument checking.
- Optional arguments.
- Stack balance.
- Buffer management.
- Error construction.
- Library registration.
- Reference management.
- Loading helpers.

Use Leaves API naming conventions.

## Stack Discipline

For every changed C library function identify:

- Number of input stack values.
- Temporary stack usage.
- Required stack capacity.
- Number of returned results.
- Error paths.
- Yield behavior when applicable.

A return value from a native library function generally
represents the result count, not the script value itself.

## Strings

Leaves strings are byte sequences.

Preserve embedded zero bytes.

Prefer length-aware operations when handling script strings.

Do not replace length-aware operations with strlen
without demonstrating that null termination is sufficient.

Do not assume all strings are valid UTF-8.

## Numeric Functions

Preserve runtime numeric types and conversion rules.

Review:

- Integer results.
- Floating-point results.
- Numeric boundaries.
- Domain errors.
- Platform math library differences.
- Random number initialization.
- Random number state behavior.

Do not replace algorithms solely because a newer
standard library facility exists.

## Resource Management

Review:

- File handles.
- Native allocations.
- Userdata resources.
- Error cleanup.
- Closing semantics.
- Finalization behavior.
- Non-local error propagation.

Do not assume normal function return always occurs.

## Platform-specific Libraries

Use the leaves-platform skill for:

- Filesystem integration.
- Environment variables.
- Process integration.
- Console behavior.
- Native time facilities.
- Platform-specific IO behavior.

Do not introduce Windows-only semantics into common
standard library code.

## New Features

Do not add new script-visible functions, libraries,
or incompatible behavior without an approved design.

Internal implementation improvements are permitted
when verified.

## Verification

For each changed library test:

- Normal arguments.
- Boundary arguments.
- Optional arguments.
- Missing arguments.
- Invalid arguments.
- Return counts.
- Error behavior.
- Relevant metamethods.
- Reference implementation equivalence.

## Completion Report

Report:

- Changed library.
- Affected script-visible functions.
- C API changes.
- Stack balance considerations.
- Resource management implications.
- Compatibility differences.
- Test results.
