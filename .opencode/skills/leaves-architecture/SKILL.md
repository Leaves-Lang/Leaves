---
name: leaves-architecture
description: Design, analyze, and maintain the architecture of Leaves, a C23 scripting language derived from Lua 5.5.1. Use when organizing source directories, defining subsystem boundaries, reviewing dependencies, designing internal interfaces, or planning structural refactoring.
---

# Leaves Architecture

## Objective

Maintain a lightweight and understandable architecture
that preserves the implementation philosophy of Lua while
improving source organization and maintainability.

Architecture should serve the implementation.

Do not create abstractions solely to satisfy an
architectural pattern.

## References

Read these references as needed, relative to this skill:

- references/architecture.md
- references/dependencies.md

Inspect existing project documentation:

- docs/architecture/
- docs/decisions/
- docs/migration/

## Architecture Principles

1. Preserve Lua's simplicity.
2. Keep subsystem responsibilities explicit.
3. Minimize unnecessary dependencies.
4. Keep public and private interfaces separate.
5. Prefer direct function calls.
6. Avoid unnecessary runtime dispatch.
7. Avoid unnecessary object-oriented patterns.
8. Keep platform-specific code localized.
9. Preserve hot-path performance.
10. Make ownership and lifetime rules explicit.

## Initial Analysis

Before changing architecture:

1. Inspect the actual source tree.
2. Identify existing subsystem boundaries.
3. Inspect header dependencies.
4. Identify public interfaces.
5. Identify internal interfaces.
6. Inspect build target dependencies.
7. Identify generated and platform-specific files.
8. Determine affected runtime invariants.

Do not infer subsystem responsibilities from filenames alone.

## Subsystem Responsibilities

### Public API

Responsible for:

- Public C API.
- Stack access.
- Value conversion.
- Function invocation.
- Embedding interfaces.

### Core

Responsible for:

- Runtime object representation.
- State representation.
- Strings.
- Tables.
- Functions.
- Closures.
- Metamethod representation.

### Memory

Responsible for:

- Runtime allocation.
- Reallocation.
- Memory accounting.
- Garbage collection.
- Object traversal.
- Finalization.

### Compiler

Responsible for:

- Source input.
- Lexical analysis.
- Parsing.
- Code generation.
- Instruction definitions.
- Binary chunk serialization.

### Virtual Machine

Responsible for:

- Instruction execution.
- Function execution.
- Call frames.
- Stack management.
- Runtime error propagation.
- Debug execution support.

### Standard Library

Responsible for:

- Script-visible libraries.
- Standard functions.
- Module loading.
- Auxiliary functionality.

### Platform

Responsible for:

- Operating system integration.
- Native dynamic library loading.
- Console integration.
- Platform-specific filesystem behavior.

### Tools

Responsible for:

- Interactive interpreter.
- Command-line argument processing.
- Standalone bytecode compiler.

## Refactoring Rules

When moving source files:

- Preserve implementation semantics.
- Update include paths.
- Update CMake source lists.
- Update generated dependencies.
- Update relevant documentation.
- Check filename collisions.
- Check case-sensitive filesystem compatibility.

When introducing a new module:

- Explain its responsibility.
- Explain why existing modules are insufficient.
- Define its ownership rules.
- Define its dependencies.
- Avoid unnecessary public interfaces.

## Header Policy

Prefer:

- Minimal header dependencies.
- Forward declarations where valid.
- Private implementation details.
- Conventional include guards.
- Explicit internal include paths.

Avoid:

- Unnecessary public header exposure.
- Circular includes introduced by refactoring.
- Hidden reliance on transitive includes.
- Header names conflicting with standard headers.
- Large implementations in headers without justification.

Preserve required Lua prefix and configuration header ordering.

## Critical Constraint

Lua runtime subsystems are inherently interconnected.

Do not attempt to force a perfectly layered dependency
architecture by introducing inefficient abstraction layers.

Some mutual runtime dependencies are legitimate.

Document them instead of hiding them.

## Output

For architectural tasks provide:

1. Existing structure.
2. Identified problems.
3. Proposed structure.
4. Affected files.
5. Dependency changes.
6. Compatibility implications.
7. Runtime risks.
8. Implementation sequence.
9. Verification requirements.

Write architectural reports in Chinese.

## Completion Criteria

- Responsibilities remain understandable.
- No unnecessary runtime abstractions are introduced.
- Public API boundaries remain explicit.
- Build targets reflect the new structure.
- Relevant tests have been executed when available.
- Architectural decisions are documented.