# Leaves Verification Matrix

## Build Matrix

| Platform | Compiler | Profile |
|---|---|---|
| Windows x64 | LLVM Clang | Debug |
| Windows x64 | LLVM Clang | Release |
| Windows x64 | LLVM Clang | ASan when supported |
| Linux x64 | LLVM Clang | Debug |
| Linux x64 | LLVM Clang | Release |
| Linux x64 | LLVM Clang | ASan |
| Linux x64 | LLVM Clang | UBSan |
| macOS ARM64 | Supported Clang | Debug |
| macOS ARM64 | Supported Clang | Release |
| macOS ARM64 | Supported Clang | ASan when supported |
| macOS ARM64 | Supported Clang | UBSan when supported |

Additional architectures may be added when available.

An intended target is not a verified target.

## Subsystem Matrix

| Subsystem | Required verification |
|---|---|
| API | Public API clients, stack discipline |
| Core | Values, objects, representation |
| Strings | Binary strings, interning behavior |
| Tables | Lookup, growth, deletion, iteration |
| Memory | Allocation, failure, accounting |
| GC | Reachability, finalizers, weak references |
| Compiler | Grammar, diagnostics, code generation |
| VM | Instruction behavior, control flow |
| Bytecode | Serialization, loading, execution |
| Standard Library | Function contracts, errors |
| Module System | Search paths, caching, native modules |
| Platform | Filesystem, console, dynamic loading |

## Task-based Minimum Verification

### Documentation-only Changes

- Review documentation consistency.
- Check relevant links and source references.

### File Relocation

- Configure.
- Compile.
- Run smoke tests.

### Symbol Renaming

- Compile all affected targets.
- Compile representative API clients.
- Check exported symbols.
- Run smoke tests.

### C23 Modernization

- Compile Debug and Release when available.
- Run affected subsystem tests.
- Inspect compiler diagnostics.

### Memory Changes

- Run memory tests.
- Run relevant GC tests.
- Run applicable sanitizers.
- Run regression tests.

### VM Changes

- Run language tests.
- Run differential tests.
- Run runtime tests.
- Run applicable performance benchmarks.

### Compiler Changes

- Run grammar tests.
- Run compilation failure tests.
- Run bytecode round trips.
- Run differential execution.

### Performance Changes

- Establish baseline.
- Validate correctness.
- Measure candidate.
- Evaluate variability.
- Record results.

## Verification Status

PASS:

Executed successfully.

FAIL:

Executed and failed.

SKIP:

Intentionally excluded for a documented reason.

BLOCKED:

A required dependency or condition is unavailable.

NOT_RUN:

Not executed.

Never substitute one status for another.
