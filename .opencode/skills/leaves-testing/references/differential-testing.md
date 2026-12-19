# Differential Testing Reference

## Purpose

Compare Lua 5.5.1 reference behavior with Leaves
candidate behavior for compatible script inputs.

## Execution Layout

    out/
      reference/
        lua.exe
      build/
        windows-clang-debug/
          leaves.exe

    tests/
      differential/
        arithmetic.leaf
        closures.leaf
        tables.leaf

Executable locations are examples.

Discover actual paths from the build configuration.

## Basic Execution

Reference Lua may execute a compatible .leaf source
file explicitly without requiring the Lua filename suffix.

Example:

```powershell
& $ReferenceLua $TestFile
& $CandidateLeaves $TestFile
```

Capture both executions independently.

## Capture Requirements

For each execution capture:

- Executable.
- Arguments.
- Working directory.
- Environment overrides.
- Exit status.
- Raw stdout.
- Raw stderr.
- Execution time.
- Timeout status.

Use byte-preserving capture when binary output matters.

Do not rely on shell text conversion for binary tests.

## Comparison Modes

### Exact

Use for deterministic text or binary data.

### Structured

Use for explicitly serialized test results.

### Semantic

Use when valid outputs may differ in presentation
but must satisfy the same contract.

### Expected Failure

Verify that both implementations reject the input
with the intended failure category.

## Approved Differences

May include:

- Product name.
- Version strings.
- Source filename.
- Default file extension.
- Module search paths.
- Native module entry names.
- Independent binary signatures.

Record each normalization rule.

## Nondeterministic Cases

Avoid direct equality for:

- Memory addresses.
- Unspecified table iteration order.
- Uncontrolled random values.
- Real-time clock values.
- Temporary filenames.
- Operating system message text.

Prefer deterministic test design.

For tables, compare semantic contents rather than
assuming a stable iteration order.

## Result Record

Suggested structure:

```json
{
  "test": "arithmetic.leaf",
  "reference": {
    "executed": false,
    "exitCode": null
  },
  "candidate": {
    "executed": false,
    "exitCode": null
  },
  "comparison": "exact",
  "status": "NOT_RUN"
}
```

## Difference Investigation

For each unexpected difference:

1. Confirm reproducibility.
2. Verify matching numeric configuration.
3. Verify input equivalence.
4. Verify working directory.
5. Verify environment differences.
6. Minimize the test.
7. Identify the relevant subsystem.
8. Compare with the language manual.
9. Classify the result.

Possible classifications:

- Candidate regression.
- Reference-specific behavior.
- Approved Leaves difference.
- Platform difference.
- Undefined or unspecified behavior.
- Test harness error.
- Unresolved.

Do not classify an unexplained difference as approved.
