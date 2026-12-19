# Leaves Bootstrap Workflow

## Execution Mode

INSPECT + VERIFY

## Coordinator

leaves-architect

## Objective

Establish and verify the engineering foundation required to begin the
controlled migration of Lua 5.5.1 into Leaves.

This workflow evaluates project readiness.

It does not implement the Leaves runtime.

## Required Skills

Load as applicable:

- leaves-architecture
- leaves-migration
- leaves-c23
- leaves-cmake
- leaves-platform
- leaves-testing
- leaves-review
- leaves-documentation

Do not load unrelated references.

## Global Restrictions

- Do not modify AGENTS.md.
- Do not modify production source files.
- Do not modify reference source files.
- Do not perform source migration.
- Do not introduce new language features.
- Do not perform automatic renaming.
- Do not perform automatic formatting.
- Do not perform optimization.
- Do not install dependencies.
- Do not change system configuration.
- Do not commit or push changes.

Only approved verification artifacts may be generated under out/.

Shared project documentation may be updated by the primary architect
when explicitly authorized.

## Stage 1: Workspace Discovery

The primary architect shall:

1. Inspect project instructions.
2. Identify existing project configuration.
3. Inspect the actual directory structure.
4. Inspect the current working tree.
5. Identify the current development phase.
6. Confirm the intended project requirements.

Report missing information.

Do not assume the repository matches the proposed architecture.

## Stage 2: Assign Independent Investigations

Delegate independent investigations when the required Agents are
available.

### leaves-researcher

Investigate:

- Presence of the Lua 5.5.1 reference.
- Actual source location.
- Version evidence.
- Source file organization.
- Upstream license information.
- Major subsystem boundaries.
- Potential file mapping issues.

Do not modify files.

### leaves-engineer

Investigate:

- Root CMake configuration.
- Preset compatibility.
- Compiler selection.
- C23 language requirements.
- Optional library feature detection.
- Build output paths.
- Platform configuration.
- Formatting configuration.
- Static analysis configuration.

Identify concrete configuration problems.

Do not correct them during investigation.

### leaves-tester

Investigate:

- Existing test infrastructure.
- CTest integration.
- Test preset behavior.
- Reference interpreter availability.
- Differential testing requirements.
- Sanitizer configuration.
- Potential smoke-test strategy.
- Missing verification prerequisites.

Do not modify production code.

### leaves-reviewer

Independently investigate:

- Project rule consistency.
- Agent permission boundaries.
- Source and reference separation.
- License preservation.
- Root configuration consistency.
- Documentation accuracy.
- Cross-platform assumptions.
- Unexpected repository risks.

Report findings independently.

## Stage 3: Toolchain Inspection

Inspect the relevant installed tools using authorized commands.

Examples include:

    git --version

    clang --version

    cmake --version

    ninja --version

    clang-format --version

    clang-tidy --version

    opencode --version

    opencode agent list

Use commands supported by the actual installed versions.

Do not assume a tool is functional merely because a version is printed.

On Windows, identify applicable SDK, UCRT and linker requirements.

## Stage 4: Configuration Validation

When supported and authorized, inspect configuration using commands
such as:

    clang-format --style=file --dump-config

    clang-tidy --verify-config

    cmake --list-presets=all

Validate:

- Configuration parsing.
- Recognized options.
- Available presets.
- Required compiler.
- Intended target platform.
- Output directory placement.

Do not automatically rewrite configuration files.

## Stage 5: Bootstrap Configuration

Inspect the actual CMake presets before execution.

If an appropriate isolated bootstrap preset exists and configuration
execution is authorized, configure it.

For example, on Windows:

    cmake --preset windows-bootstrap

Use equivalent platform-specific presets only when available.

Before execution, verify that the build directory is isolated under
out/.

Inspect the result of:

- Compiler detection.
- Compiler target selection.
- Standard language mode.
- Required C23 features.
- Optional C23 language features.
- Optional C23 library features.
- Platform headers.
- Linking capability.

If configuration fails, inspect relevant diagnostics and configuration
logs.

Do not weaken C23 requirements merely to obtain a successful
configuration.

## Stage 6: Evaluate C23 Support

Produce separate assessments for:

### Language

- __STDC_VERSION__
- bool
- true and false
- nullptr
- static_assert
- alignof
- constexpr objects
- typeof
- Type inference using auto.
- Empty initialization.
- Fixed underlying enum types.
- Standard attributes.

### Standard Library

- stdckdint.h
- stdbit.h
- Required standard headers.
- Available platform runtime library.

Distinguish:

- Confirmed support.
- Missing support.
- Optional support.
- Not tested.

Do not infer full C23 implementation from the selected compiler mode.

## Stage 7: Evaluate Reference Readiness

Determine whether the reference source is suitable for future baseline
construction.

Check:

- Exact version.
- Source completeness indicators.
- License text.
- Source isolation.
- Build strategy.
- Required platform configuration.
- Test availability.

Do not modify or build directly inside the reference source directory.

Do not silently use another release.

## Stage 8: Consolidate Findings

The primary architect shall combine independent findings.

Classify issues as:

- P0
- P1
- P2
- P3
- INFO

For each blocking issue identify:

- Evidence.
- Impact.
- Required correction.
- Responsible Agent.
- Verification method.

Resolve conflicting reports by inspecting direct evidence.

## Stage 9: Readiness Decision

Evaluate the following gates separately:

### Gate A: Project Configuration

Project configuration is readable and internally consistent.

### Gate B: Toolchain

The required compiler and build tools are available.

### Gate C: C23 Baseline

Required C23 language features have been demonstrated.

### Gate D: Bootstrap

The isolated bootstrap configuration succeeds.

### Gate E: Reference

The intended Lua 5.5.1 reference has been identified.

### Gate F: Testing Strategy

A credible reference baseline and differential testing strategy exists.

Use the following states:

- PASS
- FAIL
- BLOCKED
- NOT_RUN

A successful bootstrap configuration does not prove that the Leaves
runtime builds or executes.

A successful toolchain check does not prove that source migration may
begin.

## Stage 10: Documentation

When explicitly authorized, the primary architect may maintain:

- docs/progress/STATUS.md
- docs/progress/TASKS.md
- docs/progress/KNOWN_ISSUES.md
- docs/development/TOOLCHAIN.md
- docs/development/C23_FEATURES.md
- docs/development/BUILD.md

Record observed results only.

Do not create false completion records.

## Stopping Conditions

Stop before implementation if:

- The C23 baseline is unavailable.
- Required configuration is invalid.
- Existing project instructions conflict.
- Important permissions are unavailable.
- The reference version cannot be established.
- A required architectural decision is unresolved.

Independent checks may continue when they do not depend on the blocked
component.

## Final Deliverable

Respond in Chinese.

### 1. 工程初始化概览

### 2. Agent 调研结果

### 3. 开发工具链

### 4. 工程配置验证

### 5. C23 能力矩阵

### 6. Lua 参考源码状态

### 7. 测试基础设施

### 8. 问题清单

### 9. 验收结果

| Gate | Status | Evidence |
|---|---|---|

### 10. 当前开发准备度

### 11. 建议修复顺序

### 12. 建议下一阶段任务

Conclude by stating exactly which development activities are ready and
which remain blocked.
