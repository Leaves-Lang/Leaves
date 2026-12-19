# Leaves Research Task

## Execution Mode

READ_ONLY

## Objective

Investigate the following subject:

{{TOPIC}}

Determine how the existing implementation works and identify the
requirements for a safe Leaves implementation.

This is a research task, not an implementation task.

## Research Scope

- Target subsystem: {{TARGET}}
- Relevant files: {{FILES}}
- Questions: {{QUESTIONS}}
- Expected deliverable: {{DELIVERABLE}}

## Source of Truth

Use the following evidence where available:

1. Verified local Lua 5.5.1 source code.
2. Existing Leaves source code.
3. Accepted project decisions.
4. Matching upstream documentation.
5. Applicable C23 language requirements.
6. Relevant platform documentation.

Do not silently substitute:

- Lua 5.4.
- LuaJIT.
- Another Lua 5.5 release.
- An unrelated implementation.
- An unverified online source snapshot.

If the required version is unavailable, report that limitation.

## Constraints

- Do not modify files.
- Do not implement changes.
- Do not execute build commands.
- Do not run tests.
- Do not perform automated transformations.
- Do not invent missing implementation details.

## Investigation

### 1. Locate the implementation

Identify:

- Relevant source files.
- Header dependencies.
- Public declarations.
- Internal declarations.
- Data structures.
- Macros.
- Configuration branches.

### 2. Explain responsibilities

Determine:

- What the subsystem does.
- What it does not do.
- Which subsystem owns its state.
- Which components depend on it.
- Which assumptions it makes.

### 3. Trace execution

Identify important execution paths.

Trace relevant:

- Function calls.
- State transitions.
- Input validation.
- Allocation behavior.
- Error propagation.
- Cleanup behavior.
- Exceptional control flow.

### 4. Identify invariants

Consider:

- Object lifetime.
- Ownership.
- Stack validity.
- GC reachability.
- Write barriers.
- Thread and coroutine state.
- Numeric semantics.
- Pointer validity.
- Allocation failure.
- Observable script behavior.

Only include applicable invariants.

### 5. Identify portability requirements

Investigate applicable differences between:

- Windows.
- Linux.
- macOS.

Distinguish C language requirements from compiler extensions and
platform-specific library behavior.

### 6. Evaluate migration opportunities

Classify potential changes as:

- Preserve unchanged.
- Rename only.
- Relocate only.
- Mechanical adaptation.
- Safe C23 modernization.
- Requires additional investigation.
- Requires behavioral validation.
- Requires architectural approval.

Do not recommend a change merely because it uses newer syntax.

## Evidence Requirements

For significant findings, provide:

- File path.
- Symbol name.
- Relevant line range when available.
- Observed behavior.
- Explanation of its importance.

Avoid unsupported conclusions.

## Deliverable

Respond in Chinese using the following structure:

### 调研目标

### 已检查的资料

### 原始实现概述

### 文件与符号

### 数据结构

### 依赖关系

### 主要执行流程

### 核心不变量

### 错误处理

### 平台差异

### 可迁移内容

### 不建议修改的内容

### 风险和待确认问题

### 建议实施顺序

### 建议测试

Clearly label proposed behavior separately from observed behavior.
