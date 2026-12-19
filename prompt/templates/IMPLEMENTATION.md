# Leaves Implementation Task

## Execution Mode

IMPLEMENT

## Objective

Implement the following approved task:

{{TASK}}

## Scope

### Allowed Files

{{FILES}}

### Allowed Directories

{{DIRECTORIES}}

### Excluded Areas

{{EXCLUSIONS}}

### Reference Implementation

{{REFERENCE}}

## Acceptance Criteria

{{ACCEPTANCE_CRITERIA}}

## Project Requirements

- Use the approved C23 baseline.
- Preserve Lua scripting syntax.
- Preserve intended runtime semantics.
- Follow Leaves naming conventions.
- Preserve the established C coding style.
- Use English source code comments.
- Use Chinese project documentation.
- Keep the implementation portable.

## Phase 1: Preparation

Before editing:

1. Inspect the relevant working tree state.
2. Read applicable project instructions.
3. Load the required Skills.
4. Inspect the existing implementation.
5. Inspect the relevant reference implementation.
6. Identify affected dependencies.
7. Confirm that the requested scope is sufficient.
8. Identify existing user changes.

Do not overwrite unrelated modifications.

## Phase 2: Behavioral Contract

Identify:

- Required inputs.
- Required outputs.
- Observable behavior.
- Error behavior.
- Ownership rules.
- Allocation behavior.
- Relevant invariants.
- Compatibility requirements.

For high-risk tasks, request approval if the behavioral contract is
uncertain.

## Phase 3: Implementation Plan

Prepare a short implementation plan.

For each step specify:

- Files affected.
- Reason for the change.
- Expected behavioral effect.
- Verification method.

Avoid unrelated cleanup.

## Phase 4: Implementation

Implement the smallest coherent solution.

Prefer:

- Existing project conventions.
- Existing data structures.
- Existing algorithms.
- Local changes.
- Clear ownership.
- Explicit error handling.
- Portable language features.

Avoid:

- Unnecessary abstractions.
- Premature optimizations.
- Project-wide replacements.
- Unverified compiler assumptions.
- Changes to unrelated interfaces.
- Silent changes to error behavior.
- Formatting unrelated code.

Do not combine migration, modernization and optimization unless the
approved task explicitly requires it.

## Phase 5: Self-Review

Inspect the resulting changes.

Check:

- Correctness.
- Scope compliance.
- Naming.
- Coding style.
- Error paths.
- Resource ownership.
- Portability.
- Integer conversions.
- Allocation sizes.
- Applicable runtime invariants.

Compare against the reference behavior where relevant.

## Phase 6: Verification

Run the applicable authorized verification:

- Configuration.
- Compilation.
- Unit tests.
- Regression tests.
- Differential tests.
- Sanitizer tests.
- Public API tests.
- Platform-specific tests.

Do not require unrelated verification for a narrowly scoped task.

Do not claim that unavailable tests passed.

## Phase 7: Independent Review

Request independent review when required by the risk level.

Provide the reviewer with:

- Original objective.
- Approved scope.
- Behavioral contract.
- Changed files.
- Verification evidence.
- Known limitations.

Do not ask the reviewer to silently correct the implementation.

## Completion

A task may be marked IMPLEMENTED when the approved implementation
exists.

A task may be marked VERIFIED only after all required acceptance
criteria have been demonstrated.

## Final Report

Respond in Chinese.

Include:

### 实施目标

### 修改文件

### 实现说明

### 兼容性分析

### 验证结果

| Check | Status | Evidence |
|---|---|---|

### 未解决问题

### 当前任务状态

### 下一步建议
