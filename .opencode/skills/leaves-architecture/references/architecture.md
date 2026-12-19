# Leaves Architecture Reference

## Target Source Layout

    include/
      leaves/
        leaves.h
        leavesaux.h
        leavesconf.h
        leaveslib.h
        leavesver.h

    src/
      api/
      core/
      compiler/
      memory/
      platform/
        windows/
        posix/
        macos/
      stdlib/
      vm/

    tools/
      leaves/
      leavesc/

    tests/
    benchmarks/
    examples/

## Public Headers

### leaves.h

Primary public C API.

Contains:

- Public types.
- API declarations.
- Public constants.
- Status codes.
- Public stack manipulation interfaces.

### leavesaux.h

Auxiliary library API.

Contains:

- Convenience functions.
- Argument validation.
- Buffer facilities.
- Library registration.
- Auxiliary loading operations.

### leaveslib.h

Standard library registration interfaces.

### leavesconf.h

Public build and ABI configuration.

### leavesver.h

Version and compatibility information.

Do not expose internal runtime representations through
public headers without an explicit API design decision.

## Runtime Representation

Preserve the established roles of:

- TValue
- Value
- GCObject
- TString
- Table
- Node
- Closure
- Proto
- UpVal
- CallInfo
- StkId
- global_State
- lv_State

Do not redesign these types solely for naming consistency.

## Runtime Pipeline

    Source text
        |
        v
    Input stream
        |
        v
    Lexer
        |
        v
    Parser and code generator
        |
        v
    Function prototype
        |
        v
    Virtual machine
        |
        v
    Runtime values

The parser and code generator may cooperate directly.

Do not introduce a mandatory intermediate AST unless
a separate approved design requires one.

## Bytecode Pipeline

    Source
      |
      v
    Compiler
      |
      v
    Function prototype
      |
      +----> VM execution
      |
      +----> Bytecode serialization

    Bytecode file
      |
      v
    Bytecode loader
      |
      v
    Function prototype
      |
      v
    VM execution

## Design Philosophy

Leaves should remain:

- Small.
- Portable.
- Embeddable.
- Understandable.
- Efficient.

Do not introduce:

- A mandatory external VM framework.
- A dependency injection framework.
- An event bus for ordinary internal calls.
- A generic object-oriented runtime abstraction.
- A mandatory external parser generator.
- A mandatory external garbage collector.

These are not required for the initial Leaves architecture.

## Performance-sensitive Components

Treat these as hot-path candidates:

- Instruction dispatch.
- Tagged value access.
- Table lookup.
- Short string lookup.
- Function calls.
- Stack operations.
- Arithmetic helpers.
- GC write barriers.

Measure before restructuring them.