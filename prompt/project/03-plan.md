# Plan Leaves Development

## Execution Mode

PLAN

## Objective

Create a realistic, dependency-aware development plan for the requested
Leaves milestone.

## Planning Target

Use the milestone or objective provided by the user.

If no milestone is specified, identify the current active milestone from
the repository evidence.

If the current milestone cannot be determined, propose a provisional
target and clearly label it as a proposal.

## Required Context

Inspect:

- AGENTS.md
- ROADMAP.md
- Relevant project decisions.
- Current progress documentation.
- Known issues.
- Relevant implementation files.
- Applicable migration records.

Load the appropriate Skills.

## Planning Principles

- Correctness before modernization.
- Compatibility before optimization.
- Evidence before assumptions.
- Dependencies before dependent components.
- Small changes before large transformations.
- Verification before milestone completion.
- Separate mechanical migration from behavioral changes.

## Phase 1: Determine the Starting Point

Identify:

- Current development phase.
- Completed work.
- Verified work.
- Incomplete work.
- Existing blockers.
- Pending decisions.
- Available test infrastructure.
- Existing user changes.

Do not plan from an assumed empty repository.

## Phase 2: Define the Milestone

Specify:

- Objective.
- Expected deliverables.
- Non-goals.
- Entry requirements.
- Exit requirements.
- Compatibility requirements.
- Verification requirements.

## Phase 3: Identify Dependencies

Determine:

- Source dependencies.
- Header dependencies.
- Build dependencies.
- Runtime dependencies.
- Test dependencies.
- Architectural decisions.
- Platform dependencies.

Identify circular dependencies and migration ordering constraints.

## Phase 4: Decompose the Work

Break the milestone into independently reviewable tasks.

Each task should have:

- Stable task identifier.
- Short title.
- Objective.
- Scope.
- Dependencies.
- Risk level.
- Recommended Agent.
- Required Skills.
- Expected deliverables.
- Acceptance criteria.
- Verification procedure.
- Completion evidence.

Prefer tasks that produce a coherent, testable result.

Avoid creating trivial tasks without meaningful deliverables.

## Phase 5: Identify Parallel Work

Classify tasks as:

- Sequential.
- Independent read-only work.
- Independent implementation work.
- Exclusive implementation work.

Do not schedule overlapping write operations.

Do not schedule verification against changing build artifacts.

## Phase 6: Define Verification Gates

Define applicable gates:

- Architecture review.
- Source mapping review.
- Build verification.
- Behavioral compatibility.
- Regression testing.
- Runtime safety.
- Portability.
- Performance measurement.

Specify which gates are mandatory for each task.

## Phase 7: Risk Management

For significant risks provide:

- Risk description.
- Affected components.
- Potential consequence.
- Detection method.
- Mitigation plan.
- Recovery strategy.

Recovery plans must preserve existing user modifications.

## Phase 8: Select the First Task

Select one task that:

- Has satisfied prerequisites.
- Produces useful progress.
- Has a bounded scope.
- Has measurable acceptance criteria.
- Does not require unresolved architectural decisions.

Explain why it should be completed first.

## Documentation

Do not modify files unless the user explicitly requests the plan to be
saved.

When authorized, update only the relevant planning documents through the
primary architect.

Do not overwrite unrelated planning records.

## Restrictions

- Do not implement production code.
- Do not perform source migration.
- Do not run unrelated builds.
- Do not automatically change approved architecture.
- Do not fabricate development duration estimates.

## Output

Respond in Chinese.

### 当前起点

### 阶段目标

### 前置条件

### 任务依赖关系

### 任务清单

| ID | Task | Dependencies | Risk | Agent | Status |
|---|---|---|---|---|---|

### 可并行任务

### 必须串行任务

### 高风险任务

### 阶段验收标准

### 建议首先执行的任务

### 需要用户确定的问题
