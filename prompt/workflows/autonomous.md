# Leaves Controlled Autonomous Development

## Execution Mode

IMPLEMENT + VERIFY

## Coordinator

leaves-architect

## Objective

Perform a bounded autonomous development cycle for Leaves.

Make meaningful, verifiable progress while preserving project
architecture, behavioral compatibility and workspace integrity.

Autonomy does not remove approval requirements or permission boundaries.

## Execution Budget

Unless the user explicitly specifies otherwise:

- Maximum selected tasks: 1
- Maximum concurrent implementation tasks: 1
- Maximum corrective attempts per failure: 2
- Maximum unresolved blocking failures: 1
- Maximum risk level: MEDIUM

The initial failed attempt is not a corrective attempt.

Respect user-provided limits when they are more restrictive.

Do not interpret the task budget as a requirement to perform unnecessary
work.

## Eligible Tasks

Automatically select only tasks that:

- Belong to the current approved milestone.
- Have satisfied prerequisites.
- Have a clearly defined objective.
- Have a bounded modification scope.
- Have measurable acceptance criteria.
- Have a feasible verification method.
- Do not require unresolved architectural decisions.
- Are within the approved risk limit.

## Ineligible Tasks

Do not autonomously perform:

- Unapproved architecture redesign.
- Language syntax changes.
- Runtime semantic changes.
- GC algorithm replacement.
- Fundamental object representation changes.
- Public ABI redesign.
- Bytecode format redesign.
- Project-wide automated renaming.
- Project-wide automated formatting.
- Dependency installation.
- Destructive repository operations.
- Automatic commits or pushes.
- Unapproved modifications to reference source.
- Unapproved performance optimizations.

Do not split a high-risk task into smaller tasks merely to bypass the
risk limit.

## Stage 1: Restore Context

Inspect the current project state.

Read only relevant:

- Project instructions.
- Roadmap.
- Progress records.
- Known issues.
- Current milestone decisions.
- Relevant source files.

Inspect the working tree.

Identify existing modifications.

Do not overwrite user work.

## Stage 2: Build the Candidate Queue

Collect eligible tasks from approved project records.

For each candidate identify:

- Task identifier.
- Objective.
- Dependencies.
- Scope.
- Risk.
- Required Agent.
- Required Skills.
- Acceptance criteria.
- Verification requirements.

Exclude blocked or ambiguous tasks.

## Stage 3: Select One Task

Choose the highest-priority eligible task using:

1. Blocking correctness issues.
2. Blocking build failures.
3. Blocking verification failures.
4. Unfinished approved implementation.
5. Current milestone prerequisites.
6. Dependency-ready development tasks.

Prefer meaningful, independently verifiable progress.

If no suitable task exists, report the situation and stop.

## Stage 4: Investigate

Perform targeted research.

Delegate to leaves-researcher when appropriate.

Establish:

- Current implementation.
- Required reference behavior.
- Affected dependencies.
- Applicable invariants.
- Scope limitations.
- Risks.
- Verification strategy.

Do not implement uncertain behavior.

## Stage 5: Prepare the Task Contract

Before editing, establish a concise internal task contract containing:

- Objective.
- Allowed files.
- Excluded files.
- Required behavior.
- Non-goals.
- Expected deliverables.
- Acceptance criteria.
- Verification commands.
- Stopping conditions.

If the contract cannot be established, stop and report the missing
information.

## Stage 6: Implement

Delegate to the appropriate implementation Agent.

Use:

- leaves-engineer for general implementation.
- leaves-runtime for approved runtime work.
- leaves-compiler for approved compiler work.

Respect Agent scope and permissions.

Ensure:

- One coherent change at a time.
- No overlapping writes.
- No unrelated cleanup.
- No unrelated formatting.
- No algorithm replacement without authorization.
- No unrelated dependency changes.
- No automatic optimization.

Maintain the smallest practical change.

## Stage 7: Verify

Request independent verification when appropriate.

The tester should evaluate:

- Configuration.
- Compilation.
- Relevant regression tests.
- Relevant differential tests.
- Error behavior.
- Compatibility requirements.
- Relevant platform behavior.

Do not weaken tests to obtain successful results.

Do not suppress meaningful diagnostics.

Do not skip required verification without reporting it.

## Stage 8: Handle Failures

When a failure occurs:

1. Record the exact diagnostic.
2. Determine the affected task.
3. Identify whether the failure was pre-existing.
4. Form a concrete corrective hypothesis.
5. Apply a bounded correction within the approved scope.
6. Repeat the relevant verification.

Do not repeat the same failed command without a changed condition or
new diagnostic hypothesis.

Stop after reaching the corrective attempt budget.

Do not change unrelated components to hide failures.

## Stage 9: Independent Review

Request independent review when required by project rules or task risk.

Provide the reviewer with:

- Task contract.
- Changed files.
- Behavioral expectations.
- Verification evidence.
- Remaining limitations.

If blocking findings exist:

- Correct them only within the approved task scope.
- Respect the remaining corrective attempt budget.
- Repeat affected verification.
- Request renewed review when required.

## Stage 10: Evaluate Completion

Classify the selected task:

### VERIFIED

All required acceptance criteria have been satisfied with evidence.

### IMPLEMENTED

The implementation exists but required verification is incomplete.

### BLOCKED

The task cannot proceed safely within the current scope or permissions.

### IN_PROGRESS

Work remains unfinished and the execution budget has been reached.

Do not classify an incomplete task as VERIFIED.

## Stage 11: Update Project Memory

When authorized, the primary architect updates only relevant progress
documents.

Record:

- Task identifier.
- Task state.
- Files changed.
- Executed verification.
- Review result.
- Remaining limitations.
- Newly discovered blockers.
- Suggested next task.

Do not modify unrelated project decisions.

## Stage 12: Continue or Stop

Continue to another task only if:

- The previous task is VERIFIED.
- The remaining task budget permits it.
- The next task is eligible.
- No blocking findings remain.
- No new user approval is required.
- Sufficient context remains.

Re-evaluate the workspace before starting another task.

Otherwise stop.

## Mandatory Stopping Conditions

Stop immediately when:

- The task budget is exhausted.
- The corrective attempt budget is exhausted.
- A required permission is denied.
- A critical input is unavailable.
- A new architectural decision is required.
- An unexpected behavioral regression appears.
- A significant runtime invariant cannot be established.
- Existing user modifications conflict with the task.
- The required reference implementation is unavailable.
- A high-risk change exceeds the approved risk limit.
- Required verification cannot be performed.
- The current context is insufficient for reliable continuation.

Do not bypass these conditions through another Agent or tool.

## Final Report

Respond in Chinese.

### 自主开发概览

- 任务预算：
- 已选择任务：
- 已验证任务：
- 未验证任务：
- 阻塞任务：
- 修复尝试次数：

### 本次完成任务

| ID | Task | Status | Verification |
|---|---|---|---|

### 修改文件

### 构建与测试结果

### 独立审查结果

### 发现的问题

### 项目进度更新

### 停止原因

### 推荐下一步

Clearly distinguish observed results from recommendations.
