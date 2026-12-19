# Leaves Test Strategy

## Directory Structure

    tests/
      smoke/
      language/
      compiler/
      bytecode/
      vm/
      memory/
      stdlib/
      module/
      api/
      platform/
      regression/
      differential/
      fixtures/

## Script Test Convention

Use self-contained .leaf files.

Prefer deterministic assertions.

Example:

```lua
local function test()
  local a = 10
  local b = 20

  assert(a + b == 30)
  assert(a * b == 200)
end

test()

print("PASS")
```

Avoid dependence on external project state.

## CTest Registration

Example:

```cmake
add_test(
  NAME leaves.smoke.hello
  COMMAND
    $<TARGET_FILE:leaves_cli>
    ${CMAKE_CURRENT_SOURCE_DIR}/smoke/hello.leaf
)

set_tests_properties(
  leaves.smoke.hello
  PROPERTIES
    LABELS "smoke"
    TIMEOUT 10
)
```

Ensure that the test target exists.

Use appropriate working directories for tests
that depend on relative paths.

## Test Labels

Recommended labels:

    smoke
    language
    compiler
    bytecode
    runtime
    memory
    stdlib
    module
    api
    platform
    regression
    differential
    slow

## Test Execution

Examples:

```powershell
ctest --preset windows-clang-debug
```

```powershell
ctest --preset windows-clang-debug -L smoke
```

```powershell
ctest --preset windows-clang-debug -L regression
```

```powershell
ctest --preset windows-clang-debug --output-on-failure
```

## Negative Tests

A negative test should verify the expected failure.

Do not treat any nonzero process exit as sufficient.

Distinguish:

- Expected script error.
- Expected compilation failure.
- Unexpected runtime failure.
- Process crash.
- Timeout.
- Test harness failure.

## C API Tests

Use small independent test programs.

Each test should specify:

- Initial state.
- Public API operations.
- Expected stack state.
- Expected results.
- Cleanup requirements.

Compile tests using public headers.

Avoid private headers unless the test is explicitly
an internal runtime test.

## Memory Tests

Recommended:

- Stack growth.
- Repeated allocations.
- Collector stepping.
- Controlled allocation failure.
- Object lifecycle.
- Weak references.
- Finalization.
- Runtime shutdown accounting.

Use bounded test workloads.

## Regression Test Naming

Suggested pattern:

    issue_0001_description.leaf
    issue_0002_description.c

Only assign an issue identifier when a corresponding
issue record exists.

## Coverage Policy

A changed behavior-sensitive subsystem should have
at least one applicable verification case.

Do not use a repository-wide pass percentage to hide
a failure in the changed subsystem.
