# Leaves Migration Phases

## Phase 00 — Infrastructure

Establish:

- AGENTS.md.
- OpenCode skills.
- Project documentation.
- Initial directory structure.
- Git configuration.

## Phase 01 — Reference Baseline

- Import original Lua 5.5.1.
- Verify source version.
- Establish reference build.
- Record compiler configuration.
- Establish basic execution tests.
- Record baseline behavior.

## Phase 02 — Build Infrastructure

- Introduce CMake.
- Introduce Ninja.
- Add Clang support.
- Add CMake Presets.
- Add feature detection.
- Establish Debug and Release profiles.
- Establish initial cross-platform configuration.

## Phase 03 — Testing

- Establish CTest.
- Add smoke tests.
- Add language regression tests.
- Add differential execution.
- Prepare C API tests.
- Prepare benchmark infrastructure.

## Phase 04 — Source Relocation

- Reorganize directories.
- Rename source files.
- Update include dependencies.
- Update source manifests.
- Preserve implementation behavior.

## Phase 05 — Identity Migration

- Rename public API.
- Rename internal API.
- Rename configuration macros.
- Rename library exports.
- Rename command-line tools.
- Update runtime branding.
- Preserve original licensing.

## Phase 06 — File Formats

- Introduce .leaf.
- Introduce .leafc.
- Update module search paths.
- Update environment variables.
- Establish independent bytecode identity.
- Update native module loading.

## Phase 07 — C23 Foundation

- Remove verified obsolete compatibility code.
- Introduce standard language features.
- Modernize compile-time constraints.
- Improve type checking.
- Review macro usage.

## Phase 08 — Core Objects

- Runtime types.
- State.
- Strings.
- Tables.
- Functions.
- Metamethods.

## Phase 09 — Memory Management

- Allocator.
- Memory size calculations.
- Garbage collection.
- Object lifetime.
- Stack relocation.

## Phase 10 — Compiler

- Lexer.
- Parser.
- Code generation.
- Instruction definitions.
- Bytecode serialization.

## Phase 11 — Virtual Machine

- Instruction execution.
- Arithmetic.
- Function calls.
- Stack operations.
- Coroutine execution.
- Error handling.

## Phase 12 — Standard Libraries

- Base.
- Coroutine.
- Debug.
- IO.
- Math.
- OS.
- Package.
- String.
- Table.
- UTF-8.

## Phase 13 — Platform Verification

- Windows UTF-8 behavior.
- Windows native module loading.
- Linux builds.
- macOS builds.
- File paths.
- Dynamic libraries.
- Platform-specific tests.

## Phase 14 — Performance

- Representative benchmarks.
- Profiling.
- Hot-path improvements.
- LTO evaluation.
- PGO evaluation.
- Code size measurements.

## Phase 15 — Release Preparation

- Full regression testing.
- Documentation review.
- License verification.
- Public API review.
- Installation verification.
- Release artifacts.

## Phase Policy

These phases are planning boundaries, not permission to
skip testing until a later phase.

Build verification, regression testing, and portability
checks should run throughout development.

A phase is complete only when its defined acceptance
criteria have been satisfied or remaining limitations
have been explicitly documented.
