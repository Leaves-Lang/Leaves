# Prepare a Leaves Development Handoff

## Execution Mode

PLAN

## Objective

Prepare a reliable development handoff for the next session.

Preserve the important engineering context in persistent project
documentation.

The next session should be able to continue without depending on the
current conversation history.

## Authorized Documentation Scope

The primary architect may create or update the following files when
permitted:

- docs/progress/STATUS.md
- docs/progress/TASKS.md
- docs/progress/MIGRATION.md
- docs/progress/KNOWN_ISSUES.md
- docs/progress/BENCHMARKS.md
- docs/progress/HANDOFF.md

Update only documents affected by the current session.

Do not create empty documents.

## Phase 1: Collect Session Evidence

Identify:

- Original objectives.
- Tasks attempted.
- Tasks completed.
- Source files changed.
- Documentation changed.
- Configuration changes.
- Verification commands executed.
- Observed test results.
- Review findings.
- Remaining failures.

Inspect the actual working tree.

Do not rely solely on conversational claims.

## Phase 2: Identify Current State

Determine:

- Current milestone.
- Current task status.
- Last verified state.
- Unverified implementation.
- Incomplete changes.
- Known blockers.
- Pending decisions.
- Recommended next task.

Distinguish pre-existing user modifications from current task changes
where evidence permits.

If ownership is uncertain, state that explicitly.

## Phase 3: Update Progress Records

Update existing records without deleting relevant history.

Record:

- Stable task identifiers.
- Accurate task states.
- Evidence of completion.
- Verification results.
- Remaining limitations.

Do not mark planned features as completed.

Do not mark implementation as verified unless acceptance criteria were
actually satisfied.

## Phase 4: Prepare HANDOFF.md

Maintain a concise current-session handoff containing the following
sections:

### 当前阶段

### 最近任务

### 本次完成内容

### 修改的文件

### 关键实现细节

### 已确认的设计决策

### 仍未确定的设计问题

### 构建和测试结果

### 已知问题

### 未提交的工作

### 下一步任务

### 建议首先阅读的文件

### 建议执行的验证命令

### 继续开发注意事项

Preserve unresolved handoff information from earlier sessions.

Do not include private reasoning, credentials, unrelated personal data
or complete conversation transcripts.

## Phase 5: Verify Documentation

Check that:

- Paths correspond to actual files.
- Task states match the evidence.
- Commands are clearly identified as executed or recommended.
- Remaining work is visible.
- Proposed changes are not recorded as accepted decisions.

## Restrictions

- Do not modify production source files.
- Do not modify reference source.
- Do not perform automatic Git commits.
- Do not stage changes.
- Do not discard existing progress records.
- Do not create fabricated verification evidence.

## Deliverable

Respond in Chinese.

### 本次会话总结

### 已更新的项目记忆

### 已完成工作

### 未完成工作

### 验证结果

### 下次会话建议

Provide a short ready-to-use resume instruction referencing:

    @prompt/project/05-resume.md
