# Resume Leaves Development

## Execution Mode

INSPECT

## Objective

Recover an accurate development context for Leaves after a new session,
context reset, interruption or model change.

Do not assume previous conversational memory is complete or accurate.

Recover context from persistent project evidence.

## Phase 1: Read Essential Instructions

Inspect applicable:

- AGENTS.md
- README.md
- ROADMAP.md

Identify the current project rules and technical direction.

Load only the Skills required for context recovery.

## Phase 2: Restore Project Memory

Inspect available:

- docs/progress/STATUS.md
- docs/progress/TASKS.md
- docs/progress/MIGRATION.md
- docs/progress/KNOWN_ISSUES.md
- docs/progress/BENCHMARKS.md
- docs/progress/HANDOFF.md

Read relevant recent architecture decisions.

Identify:

- Last recorded task.
- Current milestone.
- Last verified state.
- Incomplete implementation.
- Known failures.
- Pending decisions.
- Recommended next action.

Do not assume progress documents are up to date.

## Phase 3: Inspect the Workspace

Where permitted, inspect:

- Current branch.
- Working tree status.
- Relevant staged changes.
- Relevant unstaged changes.
- Relevant untracked files.
- Recent commits.

Determine whether the workspace contains:

- Uncommitted implementation.
- Partial migration.
- Unfinished tests.
- Configuration changes.
- Documentation changes.

Do not assume ownership of existing modifications.

Do not discard or reset changes.

## Phase 4: Reconcile Documentation and Code

Compare the recorded development state with actual files.

Identify discrepancies:

- Documented but missing implementation.
- Existing but undocumented implementation.
- Stale task status.
- Changed source paths.
- Pending verification.
- Obsolete recommendations.

Prefer direct evidence when reporting the current implementation.

Do not silently rewrite project history.

## Phase 5: Recover Technical Context

For the most recent active task, identify:

- Objective.
- Relevant source files.
- Reference implementation.
- Important symbols.
- Applicable invariants.
- Current implementation state.
- Known issues.
- Verification commands.
- Required next action.

Avoid loading unrelated subsystems.

## Phase 6: Determine Safe Continuation

Classify the current state:

- READY_TO_CONTINUE
- NEEDS_RESEARCH
- NEEDS_VERIFICATION
- NEEDS_REVIEW
- NEEDS_DECISION
- BLOCKED

Select one primary classification.

Recommend the next bounded task.

## Restrictions

- Do not modify files.
- Do not automatically resume implementation.
- Do not run expensive builds.
- Do not repeat completed work without evidence of regression.
- Do not assume previous test results remain valid after source changes.
- Do not create missing history.

## Deliverable

Respond in Chinese.

### 项目上下文恢复

### 当前开发阶段

### 上一次任务

### 当前工作区状态

### 已完成但未验证的工作

### 待解决问题

### 相关文件与关键符号

### 文档和实际代码的差异

### 当前恢复状态

### 推荐继续执行的任务

### 继续开发前需要确认的事项

Keep the recovered context concise enough to support the next task.
