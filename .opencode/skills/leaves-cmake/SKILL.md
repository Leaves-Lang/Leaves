---
name: leaves-cmake
description: Create, maintain, and troubleshoot the Leaves C23 build system using CMake, Ninja, LLVM Clang, CMake Presets, compiler feature detection, CTest, installation targets, shared libraries, static libraries, and platform-specific build profiles.
---

# Leaves CMake Development

## Objective

Maintain a portable, modern, reproducible build system
for Leaves.

Support Windows, Linux, and macOS.

The primary development configuration is LLVM Clang
on Windows using Ninja.

## References

Read:

- references/build-specification.md

Use the leaves-platform skill for OS-specific behavior.

## Initial Inspection

Inspect:

- CMakeLists.txt.
- CMakePresets.json.
- cmake/ modules.
- Existing source manifests.
- Existing build directories.
- Compiler availability.
- Generator availability.
- Windows SDK availability when applicable.

Do not assume tools are installed.

## Toolchain Inspection

On Windows, inspect available commands such as:

    Get-Command clang
    Get-Command clang-cl
    Get-Command cmake
    Get-Command ninja

Inspect versions:

    clang --version
    cmake --version
    ninja --version

Determine target triple and compiler frontend mode.

Distinguish clang from clang-cl.

Do not pass GNU-style flags blindly to a
MSVC-compatible compiler frontend.

## C Standard

Require C23 for Leaves implementation targets.

Use:

    C_STANDARD 23
    C_STANDARD_REQUIRED YES
    C_EXTENSIONS NO

Do not silently downgrade to C17 or C11.

Verify required language features independently.

## CMake Principles

- Use target-based configuration.
- Prefer explicit source manifests.
- Prefer out-of-source builds.
- Avoid global compiler flags.
- Avoid hard-coded local tool paths.
- Avoid unrestricted file globbing.
- Avoid external runtime dependencies.
- Keep the build understandable.

Use appropriate visibility:

- PRIVATE
- PUBLIC
- INTERFACE

Do not leak internal compiler options into downstream
embedding applications unnecessarily.

## Target Design

Recommended logical targets:

- leaves_static
- leaves_shared
- leaves_cli
- leaves_compiler

Recommended output names:

- leaves
- leavesc

Do not confuse logical CMake targets with output names.

Keep executable entry points out of library targets.

Handle static and shared library filename collisions
on Windows.

## Source Organization

Inspect actual migrated source files.

Never add reference Lua source files to production
Leaves targets.

Do not invent source filenames that do not exist.

Keep generated headers and build artifacts outside
the source tree.

## Feature Detection

Check individual features:

- C23 language mode.
- bool and nullptr.
- constexpr objects.
- Standard attributes.
- typeof.
- Fixed underlying enums.
- Empty initialization.
- stdckdint.h.
- stdbit.h.
- Required library operations.

Use compile-and-link probes when the library implementation
is relevant.

Do not rely only on compiler version numbers.

Ensure feature probes use the intended language standard.

## Build Profiles

Support where available:

- Debug.
- Release.
- RelWithDebInfo.
- AddressSanitizer.
- UndefinedBehaviorSanitizer.

Optional optimization profiles:

- LTO.
- PGO.

Do not enable unsafe floating-point transformations.

Do not enable architecture-specific tuning by default.

## Warning Policy

Use useful compiler warnings.

Keep strict audit warnings optional.

Do not enable -Werror globally by default.

Do not suppress all warnings to create a clean build.

Distinguish pre-existing warnings from warnings introduced
by the current change.

## Platform Integration

Use CMake platform checks where appropriate:

- WIN32
- APPLE
- UNIX

Use compiler identification and frontend detection
separately from operating system detection.

Do not assume every Windows compiler uses the same flags.

## Testing

Use CTest for test registration when available.

Prefer portable test definitions.

Use target file generator expressions where appropriate.

Avoid hard-coded executable extensions.

## Installation

Support installation of:

- Public headers.
- Interpreter.
- Bytecode compiler.
- Static library when enabled.
- Shared library when enabled.

Do not install:

- Private runtime headers.
- Reference sources.
- Temporary build files.
- Internal tests by default.

## Validation

When build configuration changes:

1. Configure a clean isolated build directory.
2. Build affected targets.
3. Run applicable tests.
4. Check Debug and Release where practical.
5. Verify expected output names.
6. Verify installation when relevant.
7. Record unavailable configurations.

## Completion Report

Report:

- Modified CMake files.
- Toolchain information.
- C23 feature support.
- Available targets.
- Configure commands.
- Build commands.
- Test commands.
- Verified configurations.
- Remaining platform limitations.
