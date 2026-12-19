# Initialize the Leaves Project

## Execution Mode

INSPECT

## Objective

Determine whether the current workspace is ready for Leaves development.

Establish an accurate engineering baseline without modifying production
source code.

This is an initialization assessment, not a source migration task.

## Project Context

Leaves is an independent scripting language project derived from
Lua 5.5.1.

The intended development baseline is:

- ISO/IEC 9899:2024, commonly called C23.
- LLVM Clang.
- CMake.
- Ninja.
- Windows as the primary development environment.
- Linux and macOS as additional target platforms.

These are project requirements, not proof of actual tool availability.

## Phase 1: Project Discovery

Inspect the repository root.

Locate:

- AGENTS.md
- README.md
- ROADMAP.md
- CHANGELOG.md
- LICENSE
- NOTICE
- CMakeLists.txt
- CMakePresets.json
- opencode.json
- .clang-format
- .clang-tidy
- .editorconfig
- .gitattributes
- .gitignore

Inspect the relevant directory structure.

Report missing files without automatically creating them.

## Phase 2: AI Engineering Environment

Inspect:

- Project instructions.
- Available Agents.
- Available Skills.
- Available Commands.
- Prompt library.
- OpenCode configuration.
- Project permissions.

Determine:

- Whether the intended primary Agent exists.
- Whether required SubAgents exist.
- Whether Skill names and paths are consistent.
- Whether configured permissions are appropriate.
- Whether conflicting instructions exist.
- Whether permissions may unintentionally grant excessive write access.

Do not assume a file is loaded merely because it exists.

## Phase 3: Development Environment

Using approved inspection commands, determine:

- Operating system.
- Host architecture.
- Active shell.
- Git version.
- Clang version.
- Clang target triple.
- CMake version.
- Ninja version.
- clang-format version.
- clang-tidy version.
- OpenCode version.

On Windows, investigate:

- Windows SDK availability.
- UCRT availability.
- Linker availability.
- Developer shell configuration.

Do not install dependencies.

Do not change system environment variables.

Do not expose unrelated environment variables or credentials.

## Phase 4: Build Configuration

Inspect:

- Required CMake version.
- CMake preset schema version.
- Configure presets.
- Build presets.
- Test presets.
- Workflow presets.
- Compiler selection.
- C language standard.
- Build output locations.
- Optional feature detection.
- Platform configuration.

Determine whether an isolated bootstrap configuration is available.

Do not treat configuration inspection as successful compilation.

## Phase 5: Repository State

Inspect the Git working tree where available.

Identify:

- Existing modifications.
- Untracked project files relevant to the task.
- Missing expected files.
- Generated artifacts inside source directories.
- Potential line-ending conflicts.

Do not modify the Git index.

Do not discard changes.

## Phase 6: Reference Source

Determine whether the required Lua 5.5.1 reference exists.

Check:

- Directory location.
- Version declarations.
- Source completeness indicators.
- License information.
- Separation from Leaves production sources.

If unavailable, identify this as a migration prerequisite.

Do not automatically download source code.

## Phase 7: Readiness Assessment

Classify each area:

- READY
- PARTIAL
- MISSING
- CONFLICT
- NOT_VERIFIED

Evaluate:

- Repository structure.
- Toolchain.
- C23 language support.
- C23 library support.
- CMake configuration.
- Editor configuration.
- OpenCode configuration.
- Reference source.
- Documentation.
- Test infrastructure.

## Restrictions

- Do not modify AGENTS.md.
- Do not modify production source files.
- Do not modify reference source files.
- Do not perform migration.
- Do not perform optimization.
- Do not automatically correct configuration issues.
- Do not commit changes.

## Deliverable

Respond in Chinese.

Provide:

### 工程初始化概览

### 已检查的文件

### 开发环境

| Component | Detected Version | Requirement | Status |
|---|---|---|---|

### AI 工程环境

### 构建系统

### C23 支持情况

### Lua 参考源码

### 存在的问题

Group issues by priority.

### 初始化准备度

### 下一步操作

Provide exact recommended verification commands where appropriate.

Clearly distinguish commands already executed from commands merely
recommended.
