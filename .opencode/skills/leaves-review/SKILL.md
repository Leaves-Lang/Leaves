---
name: leaves-review
description: Review Leaves source changes, C23 modernization, Lua migration, runtime correctness, memory management, compiler behavior, virtual machine invariants, cross-platform compatibility, API contracts, test coverage, and performance claims before integration.
---

# Leaves Code Review

## Objective

Provide a rigorous, independent review of Leaves
implementation changes.

Prioritize concrete correctness issues and compatibility
regressions over stylistic preferences.

This skill is read-only by default.

Do not modify source code during a review unless
the user explicitly requests fixes.

## References

Read:

- references/review-checklist.md
- references/risk-classification.md

Load specialized skills according to the affected code.

## Review Principles

- Verify claims against actual source code.
- Inspect the relevant surrounding implementation.
- Distinguish changed behavior from pre-existing behavior.
- Identify concrete failure conditions.
- Avoid speculative findings presented as facts.
- Explain runtime consequences.
- Prefer actionable feedback.
- Respect the intended Leaves architecture.
- Do not request unrelated redesigns.

## Initial Inspection

Inspect where applicable:

    git status --short
    git diff --stat
    git diff
    git diff --cached

Also identify:

- Untracked source files.
- Renamed files.
- Relevant build changes.
- Generated source changes.
- Relevant test changes.
- Updated documentation.

Do not assume git diff includes every relevant
workspace modification.

## Review Scope

Determine:

- Intended task.
- Affected subsystem.
- Original behavior.
- Expected behavior.
- Approved design decisions.
- Compatibility requirements.
- Risk classification.

Compare with original Lua 5.5.1 when reviewing
migration-sensitive changes.

## C23 Review

Check:

- Type correctness.
- Integer promotions.
- Signedness.
- Overflow behavior.
- Shift validity.
- Pointer arithmetic.
- Alignment.
- Object lifetime.
- Aliasing assumptions.
- Initialization.
- Attribute contracts.
- Constant-expression behavior.
- Header compatibility.

Do not assume a warning-free compilation proves
the implementation is correct.

## Macro Review

Check:

- Evaluation count.
- Evaluation order.
- Side effects.
- Lazy evaluation.
- Lvalue usage.
- Type conversions.
- Assertion behavior.
- Caller-local control flow.
- Constant-expression requirements.

Inspect affected macro call sites.

## Memory and GC Review

Check:

- Allocator ownership.
- Allocation sizes.
- Reallocation behavior.
- Failure paths.
- Object reachability.
- Stack relocation.
- Write barriers.
- Collector state transitions.
- Finalizers.
- Resource cleanup.
- Non-local control flow.

Use the leaves-memory skill for detailed review.

## Compiler Review

Check:

- Syntax compatibility.
- Token recognition.
- Operator precedence.
- Scope handling.
- Register allocation.
- Jump patching.
- Constant folding.
- Closure resolution.
- Instruction generation.
- Debug metadata.
- Bytecode format consistency.

## VM Review

Check:

- Instruction semantics.
- Register addresses.
- Program counter behavior.
- Metamethod dispatch.
- Numeric semantics.
- Function calls.
- Multiple results.
- Coroutine behavior.
- Error propagation.
- Debug hooks.

## Public API Review

Check:

- Naming conventions.
- Public header exposure.
- Function signatures.
- Calling conventions.
- Export visibility.
- Stack balance.
- Ownership requirements.
- Configuration consistency.
- Native module compatibility.

Lua API compatibility is not required.

Established Leaves API contracts must not be broken
silently.

## Platform Review

Check:

- Windows LLP64 assumptions.
- Linux and macOS LP64 assumptions.
- Filesystem paths.
- UTF-8 boundaries.
- Native library loading.
- Compiler-specific extensions.
- Platform-specific error handling.
- Unsupported compiler flags.
- Header name collisions.
- Case-sensitive filesystem behavior.

## Performance Review

Require evidence for performance claims.

Inspect:

- Benchmark methodology.
- Equivalent build settings.
- Correctness validation.
- Measurement variability.
- Workload representativeness.
- Binary size implications.
- Added hot-path overhead.

Do not reject a maintainability improvement solely
because it does not improve performance.

## Test Review

Determine:

- Which behavior changed.
- Which tests exercise that behavior.
- Whether the relevant tests were actually executed.
- Whether expected results were weakened.
- Whether failure cases are covered.
- Whether platform coverage is sufficient.
- Whether regressions have dedicated tests.

## Findings

For each finding provide:

- Severity.
- File and source location.
- Affected function or subsystem.
- Confirmed problem.
- Conditions required for the problem.
- Expected behavior.
- Actual or potential effect.
- Recommended correction.
- Suggested verification.

Do not invent exact line numbers.

If evidence is insufficient, classify the point
as a question or investigation item.

## Review Outcome

Use one of:

- APPROVED
- APPROVED_WITH_NOTES
- CHANGES_REQUESTED
- BLOCKED

Do not approve high-risk changes as fully verified
when required evidence is missing.

## Output Format

Write the review in Chinese.

Prioritize findings by severity.

Provide:

1. Review summary.
2. Scope.
3. Findings.
4. Verification evidence.
5. Missing tests.
6. Remaining uncertainty.
7. Final recommendation.

If no concrete findings exist, say so explicitly.

Do not claim the absence of all defects.
