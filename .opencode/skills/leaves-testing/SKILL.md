---
name: leaves-testing
description: Design, implement, execute, and maintain Leaves tests using CTest, script regression tests, differential execution against Lua 5.5.1, C API tests, bytecode round trips, allocator tests, garbage collector stress tests, and sanitizer-supported builds.
---

# Leaves Testing

## Objective

Provide reliable evidence that Leaves preserves
intended scripting behavior and implementation correctness.

Testing is a continuous development requirement.

## References

Read applicable references:

- references/test-strategy.md
- references/differential-testing.md
- references/test-matrix.md

Use related skills:

- leaves-cmake
- leaves-platform
- leaves-memory
- leaves-compiler
- leaves-vm
- leaves-review

## Test Infrastructure

Prefer:

- CTest.
- Self-contained .leaf scripts.
- Small C API test programs.
- Portable test harnesses.
- PowerShell commands on Windows.
- Isolated temporary directories.

Avoid mandatory external testing frameworks unless
they provide a demonstrated benefit.

## Reference Implementation

Maintain a verified unmodified Lua 5.5.1 implementation.

Ensure:

- Reference source version is known.
- Reference build configuration is recorded.
- Candidate build configuration is recorded.
- Runtime numeric types are comparable.
- Platform differences are understood.

Keep reference and candidate builds independent.

## Test Categories

### Smoke Tests

Verify:

- Interpreter startup.
- Version output.
- Simple script execution.
- Script file loading.
- Basic compilation.
- Runtime shutdown.

### Language Tests

Verify:

- Lexical rules.
- Grammar.
- Expressions.
- Operators.
- Scope.
- Functions.
- Closures.
- Tables.
- Metamethods.
- Coroutines.
- Varargs.
- Multiple returns.
- Error handling.
- Version-specific language features.

### Runtime Tests

Verify:

- Stack growth.
- Function calls.
- Tail calls.
- Upvalues.
- Numeric conversion.
- Table growth.
- String handling.
- Garbage collection.
- Protected execution.
- Coroutine suspension.

### Compiler Tests

Verify:

- Successful compilation.
- Expected compilation failures.
- Instruction generation.
- Register handling.
- Jump generation.
- Constant folding.
- Source line information.
- Bytecode serialization.

### Public API Tests

Compile representative native applications using
the Leaves public API.

Verify:

- State creation and destruction.
- Stack operations.
- Value conversion.
- Script loading.
- Function calls.
- Error handling.
- Table operations.
- Userdata.
- Custom allocators.
- Coroutine interfaces.

### Platform Tests

Verify:

- Script paths.
- Module paths.
- Unicode handling.
- Standard streams.
- File operations.
- Native modules.
- Environment variables.

## Differential Testing

Compare reference and candidate behavior for
compatible source scripts.

Capture:

- Exit status.
- Standard output.
- Standard error.
- Relevant output files.
- Explicit script assertions.

Allow only approved differences.

Do not hide genuine regressions by excessive normalization.

## Official Lua Tests

When a matching official test suite is available:

1. Verify the expected Lua source version.
2. Read its build and execution requirements.
3. Identify required internal test facilities.
4. Run the reference implementation first.
5. Classify Leaves-specific compatibility differences.
6. Run applicable tests against Leaves.
7. Document required test adaptations.

Do not assume the normal Lua source archive includes
the complete official test suite.

Do not modify original reference tests in place.

## Test Determinism

Control or account for:

- Random values.
- Time.
- Environment variables.
- Current working directory.
- Locale.
- Table iteration order.
- Memory addresses.
- Platform-specific error strings.

Avoid fragile tests that depend on unspecified behavior.

## Regression Workflow

When a test fails:

1. Preserve the failing test input.
2. Record environment and configuration.
3. Reproduce the failure.
4. Compare reference behavior.
5. Identify the affected subsystem.
6. Minimize the test case.
7. Determine the intended contract.
8. Correct the implementation when appropriate.
9. Re-run the test.
10. Keep the regression test.

Never change expected output solely to hide a failure.

## Sanitizers

Use supported sanitizer configurations.

Possible tools:

- AddressSanitizer.
- UndefinedBehaviorSanitizer.
- Leak detection when supported.

Do not assume every sanitizer is supported on
every operating system or frontend.

Record skipped configurations explicitly.

## Execution Limits

Use:

- Bounded workloads.
- Appropriate test timeouts.
- Isolated temporary directories.
- Controlled memory failure simulation.
- Reproducible random seeds when relevant.

Avoid unbounded stress tests during routine development.

## Verification Status

Use explicit statuses:

- PASS
- FAIL
- SKIP
- BLOCKED
- NOT_RUN

A test is PASS only when it has been executed and
its expected conditions were satisfied.

## Completion Report

Report:

- Commands executed.
- Environment.
- Reference configuration.
- Candidate configuration.
- Tests passed.
- Tests failed.
- Tests skipped.
- Known differences.
- New regression tests.
- Remaining coverage gaps.
