# Dependency Guidelines

## Dependency Principles

Dependencies should reflect actual implementation requirements.

The following is a conceptual dependency model, not a
strict acyclic runtime dependency graph.

## Public API

May depend on:

- Core.
- VM.
- Memory.
- Compiler.
- Auxiliary implementation.

Must not expose private runtime headers to ordinary API users.

## Core

May depend on:

- Internal configuration.
- Runtime type definitions.
- Memory services.
- Selected VM services.

Avoid direct dependencies on:

- Command-line tools.
- Interactive console behavior.
- Application-level functionality.

## Memory

May depend on:

- Runtime object definitions.
- State definitions.
- Object traversal facilities.
- Selected runtime services.

Must preserve garbage collection invariants.

## Compiler

May depend on:

- Core values.
- Runtime allocation.
- String management.
- Function prototypes.
- Instruction definitions.
- Error reporting.

Avoid dependencies on command-line argument handling.

## VM

May depend on:

- Runtime state.
- Values.
- Tables.
- Functions.
- Metamethods.
- Instruction definitions.
- Memory management.

## Standard Library

Prefer public and auxiliary APIs.

Internal APIs are permitted when already required by
the implementation or justified by a clear benefit.

Avoid exposing internal APIs merely for convenience.

## Platform

Platform-specific implementation must not become
the owner of Lua language semantics.

Keep platform differences isolated.

## Tools

The interpreter should use public or auxiliary APIs
where practical.

The standalone bytecode compiler may require internal
compiler and prototype representations.

Do not accidentally expose internal symbols through
the shared library solely to support the compiler tool.

## Header Dependency Review

Check:

- Include order.
- Hidden transitive dependencies.
- Incomplete types.
- Circular includes.
- Configuration macros.
- Standard library header collisions.
- Platform-specific declarations.

Preserve configuration and feature-test macro ordering
before system headers.