# Execute the Next Leaves Task

## Execution Mode

IMPLEMENT

## Objective

Identify and complete exactly one appropriate next development task for
Leaves.

Select the task from the actual repository state and the approved
development plan.

Do not attempt to complete an entire milestone in one execution.

## Phase 1: Restore Context

Inspect applicable:

- AGENTS.md
- ROADMAP.md
- docs/progress/STATUS.md
- docs/progress/TASKS.md
- docs/progress/MIGRATION.md
- docs/progress/KNOWN_ISSUES.md
- Relevant architecture decisions.
- Relevant implementation files.

Only read files that exist.

Inspect the current working tree where permitted.

Identify unfinished user changes before editing.

## Phase 2: Select the Next Task

Use the following priority order:

1. Blocking correctness failures.
2. Broken required builds caused by the active task.
3. Blocking verification failures.
4. Incomplete approved work.
5. Missing prerequisites for the current milestone.
6. The next dependency-ready approved task.
7. Relevant technical debt that blocks progress.

Do not select speculative optimization.

Do not automatically begin an unrelated milestone.

If multiple tasks are equally suitable, prefer the smallest task that
produces meaningful verified progress.

## Phase 3: Confirm Task Readiness

Determine:

- Task identifier.
- Objective.
- Required files.
- Allowed modification scope.
- Dependencies.
- Risk level.
- Required Skills.
- Expected behavior.
- Acceptance criteria.
- Verification requirements.

If an approved task cannot be identified, propose a task and stop before
implementation.

If the selected task requires an unresolved architectural decision,
request clarification.

## Phase 4: Research

Delegate focused investigation to the appropriate Agent when needed.

Research:

- Existing Leaves implementation.
- Relevant Lua 5.5.1 reference behavior.
- Dependencies.
- Runtime invariants.
- Platform requirements.
- Existing tests.

Avoid excessive research unrelated to the selected task.

## Phase 5: Plan

Prepare a short execution plan.

For HIGH or CRITICAL risk work:

- Document applicable invariants.
- Identify behavioral risks.
- Define independent verification.
- Obtain any required approval before editing.

For bounded and approved low-risk work, proceed without unnecessary
confirmation.

## Phase 6: Implement

Delegate implementation according to subsystem ownership.

Use the narrowest practical write scope.

Ensure:

- No unrelated changes.
- No modification of reference source.
- No automatic project-wide formatting.
- No speculative abstraction.
- No unnecessary optimization.
- No destructive Git operations.
- No overlapping modifications between Agents.

Keep changes reviewable.

## Phase 7: Verify

Select verification appropriate to the task.

Where applicable:

1. Inspect changed files.
2. Configure the relevant build.
3. Build the affected targets.
4. Run focused tests.
5. Run required regression tests.
6. Compare reference behavior.
7. Inspect relevant diagnostics.

Use isolated build directories.

Treat unavailable verification as NOT_RUN or BLOCKED.

## Phase 8: Review

Request independent review when required.

Provide:

- Task objective.
- Approved scope.
- Implementation changes.
- Behavioral requirements.
- Verification evidence.

Resolve confirmed blocking findings within the original scope when
possible.

Do not expand into unrelated fixes.

## Phase 9: Update Project Memory

After implementation and verification, the primary architect may update
the relevant existing progress records when authorized.

Record:

- Task identifier.
- Current status.
- Files changed.
- Verification results.
- Remaining limitations.
- Newly discovered issues.
- Recommended next task.

Never mark an unverified implementation as VERIFIED.

## Phase 10: Stop

Stop after completing or blocking the selected task.

Do not silently continue to another task.

## Failure Handling

If a blocking problem occurs:

1. Preserve the current workspace.
2. Identify the failure.
3. Collect available evidence.
4. Determine whether it belongs to the selected task.
5. Attempt only bounded corrective work.
6. Report unresolved issues.

Do not repeatedly execute failing commands without a new hypothesis.

## Final Report

Respond in Chinese.

### 本次任务

### 选择原因

### 实施范围

### 完成的工作

### 修改文件

### 构建与测试

| Check | Status | Evidence |
|---|---|---|

### 独立审查

### 当前任务状态

### 剩余问题

### 建议下一任务

Keep the report focused on actual work performed.
