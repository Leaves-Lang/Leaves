# Understand the Leaves Project

## Execution Mode

READ_ONLY

## Objective

Develop an accurate understanding of Leaves before participating in
development.

The goal is to understand the project as it currently exists, not to
describe an imagined final implementation.

Do not modify files.

## Project Definition

Leaves is an independent scripting language implementation derived
from Lua 5.5.1.

The project aims to preserve Lua scripting syntax and intended runtime
semantics while progressively modernizing the C implementation.

Leaves is not merely a global text replacement of Lua identifiers.

Leaves is not intended to introduce a new scripting syntax.

## Phase 1: Read Project Instructions

Locate and inspect applicable:

- AGENTS.md
- README.md
- ROADMAP.md
- CHANGELOG.md

Identify:

- Project goals.
- Non-goals.
- Architectural constraints.
- Naming conventions.
- Coding standards.
- Platform requirements.
- Compatibility requirements.
- Development process.

Do not assume that every documented goal is already implemented.

## Phase 2: Inspect Persistent Project Knowledge

Locate relevant documentation under:

- docs/architecture/
- docs/development/
- docs/decisions/
- docs/migration/
- docs/progress/

Inspect documents that actually exist.

Identify:

- Accepted decisions.
- Proposed decisions.
- Completed milestones.
- Current development phase.
- Known issues.
- Deferred work.
- Unresolved design questions.

Report inconsistencies between documentation and implementation.

## Phase 3: Inspect the Repository Structure

Identify the actual locations of:

- Public headers.
- Internal headers.
- Runtime.
- Memory management.
- Compiler.
- Virtual machine.
- Standard libraries.
- Platform abstractions.
- Command-line tools.
- Tests.
- Benchmarks.
- Reference source.
- Build configuration.

Do not assume the planned directory layout already exists.

## Phase 4: Understand Language Compatibility

Determine the intended relationship between Leaves and Lua.

Investigate confirmed requirements regarding:

- Script syntax.
- Runtime behavior.
- Numeric behavior.
- Standard libraries.
- Metamethods.
- Coroutines.
- Error handling.
- Debug facilities.
- Source file extensions.
- Bytecode identity.
- C API naming.
- Binary compatibility.

Distinguish preserved semantics from approved project differences.

## Phase 5: Understand Naming

Confirm applicable naming conventions, including:

- Leaves
- leaves
- leavesc
- .leaf
- .leafc
- lv_
- lvL_
- lvopen_
- LV_
- LEAVES_

Inspect actual project declarations before reporting implementation
status.

Do not assume every internal identifier must be renamed.

## Phase 6: Understand the Technical Architecture

Identify available implementation evidence for:

- Global state.
- Thread state.
- Tagged values.
- Runtime objects.
- String representation.
- Tables.
- Closures.
- Upvalues.
- Function prototypes.
- Call frames.
- Stack management.
- Memory allocation.
- Garbage collection.
- Lexical analysis.
- Parsing.
- Code generation.
- Bytecode.
- VM execution.
- Standard libraries.

Do not perform an exhaustive source review unless required.

Establish the major subsystem boundaries and dependencies.

If Leaves implementation files do not exist yet, describe the intended
architecture separately from the observed reference implementation.

## Phase 7: Understand the Engineering Environment

Inspect:

- C23 requirements.
- Build system.
- Compiler configuration.
- Platform support.
- Formatting settings.
- Static analysis settings.
- Test strategy.
- Agent configuration.
- Skill organization.

Determine which capabilities are configured and which have been proven.

## Phase 8: Identify Important Risks

Consider:

- GC correctness.
- Object lifetime.
- Stack relocation.
- Allocation failure.
- Numeric behavior.
- Error propagation.
- Compiler and VM consistency.
- Platform-specific behavior.
- Accidental compatibility changes.
- Unverified modernization.
- Excessive architectural changes.

Explain only risks applicable to the observed project state.

## Phase 9: Establish a Mental Model

Produce a concise understanding of:

1. What Leaves is.
2. What Leaves is not.
3. What must remain compatible.
4. What is intentionally independent.
5. What currently exists.
6. What is planned.
7. What remains undecided.
8. What should happen next.

## Restrictions

- No file modifications.
- No source migration.
- No automatic formatting.
- No configuration changes.
- No builds.
- No tests.
- No optimization.
- No speculative implementation.

## Output

Respond in Chinese.

Use the following structure:

### 1. 项目定位

### 2. 核心设计目标

### 3. 非目标

### 4. 当前实际目录结构

### 5. 目标架构

### 6. Lua 兼容性要求

### 7. Leaves 独立设计

### 8. C23 技术路线

### 9. 构建与平台

### 10. Agent 和 Skill 体系

### 11. 当前开发阶段

### 12. 已确认的技术决策

### 13. 尚未确认的问题

### 14. 主要技术风险

### 15. 建议下一步

For important conclusions, reference the relevant project files.

End with a short statement describing whether sufficient information is
available to begin implementation.
