# Assess the Current Leaves Project

## Execution Mode

INSPECT

## Objective

Determine the actual implementation and verification status of Leaves.

Produce an evidence-based assessment of the current repository.

Do not rely exclusively on documentation, previous conversation summaries
or planned milestones.

## Assessment Principles

- Source files prove that code exists.
- Build configuration proves that a configuration exists.
- Successful compilation proves only the tested build.
- Passing tests prove only the executed test coverage.
- Documentation does not prove implementation.
- Existing implementation does not prove correctness.
- A planned milestone is not a completed milestone.

## Phase 1: Collect Evidence

Inspect available:

- Project instructions.
- Git working tree.
- Roadmap.
- Progress documentation.
- Architecture decisions.
- Migration records.
- Source directories.
- Public headers.
- Build configuration.
- Test configuration.
- Existing verification reports.

Do not execute builds or tests unless separately authorized.

## Phase 2: Evaluate Engineering Infrastructure

Assess:

- Repository organization.
- C23 configuration.
- Compiler configuration.
- CMake targets.
- Platform configuration.
- Formatting tools.
- Static analysis.
- Test infrastructure.
- Benchmark infrastructure.
- Documentation organization.
- Agent configuration.

## Phase 3: Evaluate Migration

Determine the actual status of:

- Lua reference acquisition.
- Reference verification.
- Reference build.
- Reference test baseline.
- File mapping.
- Symbol mapping.
- Directory restructuring.
- API renaming.
- Module renaming.
- Script extension changes.
- Bytecode identity changes.
- License preservation.

## Phase 4: Evaluate Implementation

Assess each subsystem independently:

- Public API.
- Core runtime.
- Object model.
- Memory allocator.
- Garbage collector.
- String subsystem.
- Table subsystem.
- State management.
- Stack management.
- Lexer.
- Parser.
- Code generator.
- Bytecode serialization.
- Bytecode loading.
- Virtual machine.
- Standard libraries.
- Module system.
- Interpreter.
- Bytecode compiler.
- Platform support.

Only classify subsystems that can be identified from actual evidence.

## Phase 5: Evaluate Verification

Determine whether evidence exists for:

- Clean configuration.
- Debug compilation.
- Release compilation.
- Basic execution.
- Differential tests.
- Regression tests.
- C API tests.
- Memory testing.
- Sanitizer testing.
- Cross-platform testing.
- Performance measurements.

Identify stale or incomplete evidence.

## Phase 6: Compare Against the Roadmap

For each relevant milestone:

1. Identify intended outcomes.
2. Identify actual implementation.
3. Identify verification evidence.
4. Identify missing work.
5. Identify blocked dependencies.

Do not invent milestone percentages.

Only calculate completion percentages when the task set and counting
method are explicitly defined.

## Phase 7: Classify Technical Debt

Identify:

- Temporary implementation.
- Incomplete migration.
- Duplicate implementations.
- Naming inconsistencies.
- Obsolete configuration.
- Missing tests.
- Documentation drift.
- Unresolved platform assumptions.
- Unverified C23 dependencies.

Classify findings by severity and practical impact.

## Phase 8: Recommend Next Actions

Select the next three actionable tasks.

For each task specify:

- Objective.
- Dependencies.
- Scope.
- Risk.
- Suggested Agent.
- Acceptance criteria.
- Verification method.

Order tasks by dependency and engineering value.

## Restrictions

- Do not modify files.
- Do not update progress records.
- Do not implement missing functionality.
- Do not perform unrelated cleanup.
- Do not claim unverified capabilities.

## Output

Respond in Chinese.

### 工程总体评估

### 当前实际开发阶段

### 工程基础设施

| Area | State | Evidence | Missing Work |
|---|---|---|---|

### 迁移进度

### 子系统完成情况

### 测试与验证情况

### 项目文档一致性

### 主要阻塞项

### 技术债务

### 建议优先完成的三个任务

### 总体结论

Use PLANNED, IN_PROGRESS, IMPLEMENTED, VERIFIED, BLOCKED or DEFERRED
for task-level status.

Use NOT_RUN when verification has not been executed.
