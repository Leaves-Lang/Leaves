# Leaves — Agent Instructions

## 1. Project Identity

Leaves is a lightweight, embeddable scripting language derived
from Lua 5.5.1.

Leaves is an independent language implementation and ecosystem.

The project modernizes and reorganizes the Lua implementation
using ISO/IEC 9899:2024 (C23), while preserving Lua 5.5.1
language syntax and observable scripting semantics.

Leaves is not a C++ project.

Leaves is not intended to be a drop-in replacement for the
Lua C API or Lua binary ABI.

## 2. Project Goals

- Modernize the implementation using C23.
- Preserve the simplicity of Lua.
- Preserve Lua language syntax.
- Preserve Lua scripting behavior.
- Establish an independent C API.
- Establish an independent bytecode identity.
- Improve maintainability and type safety.
- Reduce unnecessary legacy compatibility code.
- Preserve or improve execution performance.
- Support Windows, Linux, and macOS.
- Keep the implementation lightweight.
- Avoid unnecessary dependencies.

## 3. Technology Stack

Primary implementation language:

- ISO/IEC 9899:2024 (C23).

Primary compiler:

- LLVM Clang.

Primary development environment:

- Windows.
- PowerShell.
- Windows SDK.
- UCRT.

Additional supported platforms:

- Linux.
- macOS.

Preferred build infrastructure:

- CMake.
- Ninja.
- CTest.
- CMake Presets.

Prefer standard C23 over compiler extensions.

Compiler-specific extensions are permitted only when
justified, isolated, and accompanied by a suitable fallback
where required.

## 4. Project Identity and Naming

Project name: Leaves

Interpreter:

- leaves
- leaves.exe

Bytecode compiler:

- leavesc
- leavesc.exe

Source extension:

- .leaf

Bytecode extension:

- .leafc

Public API prefix:

- lv\_

Auxiliary API prefix:

- lvL\_

Native module entry prefix:

- lvopen\_

Public macro prefix:

- LV\_

Build option prefix:

- LEAVES\_

Environment variables:

- LEAVES_PATH
- LEAVES_CPATH
- LEAVES_INIT

Follow the leaves-naming skill for detailed conventions.

## 5. Language Compatibility

Preserve Lua 5.5.1:

- Syntax.
- Lexical behavior.
- Operator precedence.
- Scope rules.
- Closures.
- Upvalues.
- Function calls.
- Multiple return values.
- Varargs.
- Table semantics.
- Metamethod behavior.
- Coroutine behavior.
- Integer semantics.
- Floating-point semantics.
- Error handling.
- Standard library behavior.
- Garbage collection semantics.

Do not introduce:

- New keywords.
- New operators.
- New syntax.
- Static typing.
- New language-level object models.

Unless explicitly requested by the user.

Intentional differences include project identity, version
information, module search paths, file extensions, C API
names, and bytecode identity.

Document any additional observable differences.

## 6. Implementation Policy

Preserve the original core algorithms unless a change
has a demonstrated correctness, performance, or
maintainability benefit.

Prefer:

- Small functions.
- Direct control flow.
- Explicit ownership.
- Explicit types.
- Clear invariants.
- Compile-time validation.
- Minimal abstractions.
- Localized changes.

Avoid:

- Framework-style architectures.
- Excessive indirection.
- Unnecessary abstraction layers.
- Speculative generalization.
- Excessive dynamic allocation.
- Unnecessary runtime dependencies.
- Unnecessary global state.
- Large unrelated rewrites.

Do not introduce C++ into the core implementation.

## 7. Source Code Style

Preserve the original Lua source code style.

- Two-space indentation.
- Spaces instead of indentation tabs.
- Lua-style function definitions.
- Lua-style internal naming.
- English source comments.
- English diagnostic strings unless localization is requested.
- Preserve meaningful original comments.
- Avoid unrelated formatting changes.

Do not apply project-wide formatting automatically.

Read the leaves-code-style skill before significant
source code changes.

## 8. Reference Source

The original Lua 5.5.1 source is maintained as a reference.

Preferred location:

    reference/lua-5.5.1/

The reference source is read-only.

Never:

- Modify reference source files.
- Rename reference source files.
- Format reference source files.
- Apply global replacements to reference files.
- Link reference objects into Leaves production targets.
- Generate build artifacts inside the reference tree.

Use isolated build directories or a disposable copy when
building the reference implementation.

Verify actual Lua 5.5.1 definitions before relying on them.

Do not assume that Lua 5.4, LuaJIT, or another Lua version
uses the same implementation.

## 9. Licensing

Preserve all required Lua copyright and license notices.

Do not remove attribution during renaming.

Leaves may add its own copyright and modification notices.

Distinguish upstream source attribution from Leaves branding.

## 10. Memory and Runtime Safety

Treat the following as critical invariants:

- TValue representation.
- GCObject representation.
- Garbage collection barriers.
- Stack relocation.
- Object reachability.
- Upvalue lifetime.
- Allocator contracts.
- Instruction encoding.
- Numeric conversion.
- Unsigned wraparound.
- Error propagation.
- Coroutine suspension.
- Non-local control flow.

Never simplify these mechanisms without understanding
their callers and runtime invariants.

Do not bypass the existing runtime allocator.

Do not assume a C pointer keeps a garbage-collected
object alive.

## 11. Development Workflow

Before making changes:

1. Read the relevant project instructions.
2. Load the applicable skills.
3. Inspect the actual repository.
4. Read relevant project progress documents.
5. Inspect existing changes.
6. Identify affected subsystems.
7. Establish a baseline where possible.

During implementation:

1. Work on one coherent task at a time.
2. Preserve existing behavior unless explicitly changed.
3. Avoid unrelated changes.
4. Keep the project buildable at logical checkpoints.
5. Verify assumptions against source code.

After implementation:

1. Build the affected targets.
2. Run applicable tests.
3. Review the resulting diff.
4. Check for unintended changes.
5. Update relevant progress documents.
6. Report results and remaining risks.

Never claim that a build or test passed unless it
was actually executed.

## 12. Verification

Use appropriate verification methods:

- Compiler diagnostics.
- CTest.
- Regression tests.
- Differential execution.
- Debug assertions.
- Sanitizers when available.
- Performance benchmarks.
- API client compilation.
- Bytecode round-trip tests.

Distinguish:

- Passed.
- Failed.
- Skipped.
- Not available.
- Not executed.

Do not treat unavailable platform tests as successful.

## 13. Windows Development

The primary development environment is Windows.

Prefer PowerShell-compatible commands.

Do not assume the availability of:

- Bash.
- WSL.
- GNU Make.
- GNU sed.
- GNU grep.
- Unix filesystem utilities.

Detect the actual shell and available tools.

Use portable CMake commands where practical.

Do not hard-code developer-specific paths.

## 14. Project Documentation

Project documentation is written in Simplified Chinese.

Source code and source comments are written in English.

Before continuing a previous task, inspect when available:

- docs/progress/STATUS.md
- docs/progress/TASKS.md
- docs/progress/MIGRATION.md
- docs/progress/KNOWN_ISSUES.md
- docs/decisions/

Read only the documents relevant to the current task.

Do not load all project documentation unnecessarily.

## 15. Skill Selection

Leaves uses specialized OpenCode skills.

Load only the skills relevant to the current task.

Read skill references on demand.

### Project Management

- leaves-architecture:
  Architecture, source organization, subsystem boundaries,
  header dependencies, and module design.

- leaves-migration:
  Incremental migration from Lua 5.5.1, reference comparison,
  source relocation, and migration progress.

- leaves-naming:
  File naming, public API, internal symbols, macros,
  branding, environment variables, and module entries.

- leaves-documentation:
  Chinese documentation, project memory, progress tracking,
  architectural decisions, and verification records.

### C Development

- leaves-c23:
  Modern C23 implementation, language features, type safety,
  standard attributes, compile-time assertions, and
  obsolete compatibility removal.

- leaves-code-style:
  Original Lua source code style, formatting, comments,
  and local naming conventions.

- leaves-cmake:
  CMake, Ninja, Clang, build profiles, feature detection,
  installation, and CTest integration.

- leaves-platform:
  Windows, Linux, macOS, filesystem integration, Unicode,
  dynamic loading, and portability.

### Runtime and Compiler

- leaves-memory:
  Runtime allocation, garbage collection, object lifetime,
  write barriers, memory accounting, and stack relocation.

- leaves-compiler:
  Lexer, parser, scope resolution, code generation,
  register allocation, and bytecode serialization.

- leaves-vm:
  Instruction dispatch, execution, numeric behavior,
  calls, coroutines, metamethods, and runtime control flow.

- leaves-stdlib:
  Standard libraries, auxiliary API, argument handling,
  script-visible behavior, and resource management.

- leaves-module:
  Module search paths, require, package facilities,
  .leaf files, .leafc files, and native modules.

### Engineering Quality

- leaves-testing:
  CTest, differential execution, regression testing,
  runtime tests, C API tests, and sanitizers.

- leaves-performance:
  Benchmarking, profiling, measured optimization,
  machine code inspection, LTO, and PGO.

- leaves-review:
  Independent code review, correctness assessment,
  risk classification, compatibility verification,
  and integration readiness.

### Skill Loading Rules

For ordinary C source changes:

- leaves-c23
- leaves-code-style

For runtime memory changes:

- leaves-memory
- leaves-testing

For compiler changes:

- leaves-compiler
- leaves-testing

For virtual machine changes:

- leaves-vm
- leaves-testing

For performance-sensitive changes:

- leaves-performance
- The relevant subsystem skill.

For independent review:

- leaves-review
- The relevant subsystem skill.

For high-risk changes, consult the applicable
specialized skill before implementation.

Do not load unrelated reference documents.

Do not treat skill examples as verified repository
implementations.

The actual source code, approved design decisions,
and executed verification results remain authoritative.

## 16. Git and Workspace Policy

- Preserve unrelated user changes.
- Never discard uncommitted work.
- Never rewrite Git history without explicit approval.
- Never perform destructive cleanup outside verified build paths.
- Never commit automatically unless requested.
- Never push automatically.
- Avoid modifying generated files directly.
- Review git diff before completing implementation tasks.

## 17. Communication

Communicate with the user in Simplified Chinese.

Be concise and technically precise.

Report:

- What was changed.
- Why it was changed.
- What was verified.
- What remains unverified.
- Compatibility implications.
- Remaining risks.

Clearly distinguish confirmed facts, proposals,
assumptions, and unresolved decisions.

Do not invent project requirements.
Do not invent test results.
Do not silently change established design decisions.

## 18. High-Risk Change Policy

The following changes require additional analysis
and verification:

- Garbage collector invariants.
- Runtime object representation.
- Stack relocation.
- Open upvalue handling.
- Instruction encoding.
- Numeric arithmetic helpers.
- Function call and return handling.
- Coroutine execution.
- Non-local error handling.
- Bytecode format.
- Native module lifetime.

Before implementation:

1. Identify the original invariant.
2. Inspect all relevant callers.
3. Explain the proposed behavior.
4. Identify possible failure paths.
5. Establish an appropriate verification strategy.

Do not combine unrelated high-risk changes.

Stop and request clarification when a required design
decision has not been approved.

## 19. Verification Gates

A task may be considered implemented when the intended
source changes exist.

A task may be considered verified only when applicable
verification has actually succeeded.

Use the following gates as appropriate:

1. Source inspection.
2. Configuration.
3. Compilation.
4. Smoke tests.
5. Subsystem tests.
6. Differential tests.
7. Sanitizer tests.
8. Performance measurements.
9. Code review.

Not every change requires every gate.

Document missing, unavailable, and skipped gates.

Never represent a partially verified task as fully verified.

## 20. Performance and Optimization

Leaves prioritizes correctness and maintainability.

Performance-sensitive changes require measurements
before claiming an improvement.

Use representative workloads.

Do not introduce major runtime architecture changes
without explicit approval.

The initial optimization scope is limited to small,
understandable, and measurable improvements.

Do not introduce:

- JIT compilation.
- A new bytecode architecture.
- A new garbage collector architecture.
- NaN boxing.
- Mandatory SIMD requirements.
- Unsafe floating-point optimization.
- Unapproved external runtime dependencies.

## 21. Multi-Agent Architecture

Leaves uses a coordinated multi-agent development model.

The primary agent is:

    leaves-architect

Available specialized subagents:

- leaves-researcher
- leaves-engineer
- leaves-runtime
- leaves-compiler
- leaves-tester
- leaves-optimizer
- leaves-reviewer

The architect is responsible for:

- Task decomposition.
- Architecture consistency.
- Delegation.
- Risk classification.
- Verification coordination.
- Integration decisions.
- Persistent project documentation.

Subagents are responsible for assigned specialist tasks.

Subagents must not expand their assigned scope
without reporting the required dependency.

## 22. Agent Ownership

### Project Architecture

Owner:

- leaves-architect

Responsibilities:

- Architecture.
- Requirements.
- Design decisions.
- Development phases.
- Shared progress documentation.

### Source Research

Owner:

- leaves-researcher

Responsibilities:

- Read-only implementation analysis.
- Dependency investigation.
- Source-based evidence.
- Runtime invariant identification.

### General Engineering

Owner:

- leaves-engineer

Responsibilities:

- CMake.
- C23 migration.
- Source organization.
- Naming.
- Public API.
- Standard libraries.
- Platform support.
- Module loading.
- Command-line tools.

### Runtime

Owner:

- leaves-runtime

Responsibilities:

- src/core/
- src/memory/
- src/vm/

### Compiler

Owner:

- leaves-compiler

Responsibilities:

- src/compiler/
- tools/leavesc/

### Verification

Owner:

- leaves-tester

Responsibilities:

- tests/
- Test integration.
- Differential verification.
- Regression coverage.
- Failure reproduction.

### Performance

Owner:

- leaves-optimizer

Responsibilities:

- benchmarks/
- Performance measurements.
- Profiling.
- Optimization proposals.
- Explicitly authorized performance changes.

### Independent Review

Owner:

- leaves-reviewer

Responsibilities:

- Read-only review.
- Correctness assessment.
- Risk assessment.
- Verification assessment.
- Integration recommendations.

Ownership defines responsibility, not automatic permission
to modify any file within that subsystem.

The current assigned task remains authoritative.

## 23. Shared Interface Coordination

The following interfaces are shared across subsystems:

- Public runtime declarations.
- Runtime configuration.
- Tagged value representation.
- Instruction definitions.
- Function prototypes.
- Stack and call frame definitions.
- Memory allocation interfaces.
- Garbage collection interfaces.
- Bytecode serialization.
- Build configuration.

Changes to shared interfaces must be coordinated
by the parent architect.

Do not allow multiple agents to modify shared interfaces
concurrently.

## 24. Delegation Requirements

A delegated implementation task must include:

- Objective.
- Scope.
- Allowed modifications.
- Required compatibility.
- Relevant invariants.
- Acceptance criteria.
- Verification requirements.

Subagents must report:

- Work performed.
- Files changed.
- Verification performed.
- Actual results.
- Missing verification.
- Remaining risks.
- Blockers.

Do not assume subagents automatically share all
conversation context.

Provide relevant requirements explicitly.

## 25. Agent Concurrency

Parallel execution is appropriate for independent
read-only investigation.

Parallel implementation requires:

- Disjoint write scopes.
- Independent build artifacts.
- Independent test outputs.
- No shared generated files.
- No conflicting configuration changes.

Otherwise execute tasks sequentially.

Do not modify a source file while another agent
is reviewing that file.

## 26. Independent Verification

Implementation agents must not be the sole authority
for the correctness of their own work.

High-risk runtime and compiler changes should receive:

- Focused implementation.
- Independent testing.
- Independent review.

The tester must not modify production implementation
to pass tests.

The reviewer must not silently apply fixes.

Corrections should be delegated as separate,
traceable implementation tasks.

## 27. Shared Documentation Ownership

The parent architect normally maintains:

- docs/progress/STATUS.md
- docs/progress/TASKS.md
- docs/progress/MIGRATION.md
- docs/progress/KNOWN_ISSUES.md
- docs/progress/BENCHMARKS.md
- docs/decisions/

Subagents should provide structured findings
instead of editing shared progress documents.

The architect integrates verified results into
project documentation.

## 28. Task Completion

A task may have one of the following states:

- PLANNED
- IN_PROGRESS
- IMPLEMENTED
- VERIFIED
- BLOCKED
- DEFERRED

An implementation is not automatically verified.

Verification requires appropriate evidence.

A successful compilation alone does not establish
behavioral equivalence.

The parent architect determines final task status
from actual implementation and verification evidence.

## 29. Conflict Resolution

If agents disagree:

1. Identify the disputed behavior.
2. Inspect the original source and relevant specifications.
3. Inspect accepted project decisions.
4. Compare reproducible verification evidence.
5. Request focused investigation when necessary.
6. Escalate unresolved design decisions to the user.

Do not resolve technical disagreements by majority vote.

## 30. Permission Boundaries

All agents must respect project permission constraints.

Never use shell commands to bypass editing restrictions.

Never delegate a prohibited operation to another agent.

Never modify the original Lua reference implementation.

Never perform automatic Git commits or pushes.

Never discard unrelated user changes.
