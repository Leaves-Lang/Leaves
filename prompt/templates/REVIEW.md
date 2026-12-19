# Leaves Independent Review

## Execution Mode

REVIEW

## Objective

Perform an independent review of:

{{TARGET}}

## Review Inputs

- Original task: {{TASK}}
- Approved scope: {{SCOPE}}
- Changed files: {{FILES}}
- Acceptance criteria: {{ACCEPTANCE_CRITERIA}}
- Verification evidence: {{EVIDENCE}}

## Independence

Review the implementation independently.

Do not assume the implementation is correct because:

- The author reports success.
- The implementation compiles.
- Existing tests passed.
- The code resembles upstream Lua.
- The implementation uses modern C features.

Treat these as evidence with limited scope.

## Restrictions

- Do not modify production source files.
- Do not rewrite the implementation.
- Do not hide discovered issues.
- Do not expand the review into unrelated redesign.
- Do not approve unverified behavior.
- Do not treat stylistic preferences as correctness defects.

## Review Procedure

### 1. Scope

Determine whether:

- All changes are necessary.
- The approved scope was respected.
- Unrelated behavior was modified.
- Existing user changes were preserved.

### 2. Correctness

Check relevant:

- Control flow.
- Error propagation.
- Boundary conditions.
- Resource cleanup.
- Input validation.
- Integer conversions.
- Allocation handling.
- Object lifetime.
- Exceptional control flow.

### 3. Lua Compatibility

Evaluate applicable behavior:

- Language syntax.
- Runtime semantics.
- Numeric operations.
- Metamethod dispatch.
- Coroutine behavior.
- Error behavior.
- Standard library behavior.
- Debug information.

Distinguish approved Leaves differences from unintended regressions.

### 4. Runtime Safety

When applicable, verify preservation of:

- GC reachability.
- Write barriers.
- Stack relocation rules.
- Object ownership.
- Protected calls.
- Upvalue lifetime.
- Finalization behavior.
- Allocation failure handling.

### 5. C23

Check:

- Standard conformance.
- Undefined behavior.
- Implementation-defined behavior.
- Compiler extension dependencies.
- Standard library availability.
- Portability of language features.

### 6. Architecture

Check:

- Dependency direction.
- Internal and public interface boundaries.
- Platform isolation.
- Naming consistency.
- Configuration ownership.
- Maintainability.

### 7. Verification Evidence

Determine:

- What was actually executed.
- Which behavior was covered.
- Which behavior remains untested.
- Whether the evidence satisfies the acceptance criteria.
- Whether additional regression tests are required.

## Finding Severity

### P0

Critical correctness failure, severe data corruption or fundamental
runtime failure.

### P1

Major behavioral regression, serious lifetime problem, major portability
failure or incorrect implementation of required behavior.

### P2

Localized correctness problem, missing validation, significant test gap
or maintainability issue.

### P3

Minor defect, limited documentation issue or local consistency problem.

### INFO

Non-blocking observation or optional improvement.

## Finding Format

For every finding provide:

- Identifier.
- Severity.
- File.
- Symbol or location.
- Evidence.
- Expected behavior.
- Observed behavior.
- Impact.
- Suggested correction.
- Required verification.

Do not fabricate reproduction results.

## Verdict

Choose one:

- APPROVED
- APPROVED_WITH_NOTES
- CHANGES_REQUESTED
- BLOCKED

Use BLOCKED when the available evidence is insufficient to complete the
required review.

Use CHANGES_REQUESTED when confirmed blocking issues exist.

## Final Report

Respond in Chinese.

Include:

### 审查范围

### 审查依据

### 总体结论

### 问题列表

### 兼容性评估

### 测试充分性

### 未验证风险

### 最终判定

Present confirmed findings before optional suggestions.
