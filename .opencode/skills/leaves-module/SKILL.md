---
name: leaves-module
description: Design and implement the Leaves module system, including .leaf source files, .leafc bytecode files, require, package searchers, module caching, environment variables, installation paths, native DLL and shared library loading, and lvopen_ entry points.
---

# Leaves Module System

## Objective

Establish an independent Leaves module ecosystem
while preserving Lua 5.5.1 module-loading semantics
where applicable.

## References

Read:

- references/module-system.md
- references/native-modules.md

Use related skills:

- leaves-platform
- leaves-compiler
- leaves-stdlib
- leaves-naming
- leaves-testing

## Project Identity

Source extension:

    .leaf

Bytecode extension:

    .leafc

Native entry prefix:

    lvopen_

Environment variables:

    LEAVES_PATH
    LEAVES_CPATH
    LEAVES_INIT

## Module Loading

Inspect the implementation of:

- require.
- package.loaded.
- package.preload.
- package.searchers.
- package.path.
- package.cpath.
- Search path expansion.
- Script loaders.
- Native loaders.
- Loader return values.
- Module caching.

Preserve the actual reference behavior except for
approved Leaves-specific differences.

## Search Paths

Replace default Lua source search extensions with
Leaves source extensions.

Do not use .lua as a default module extension unless
a compatibility mode is explicitly approved.

Support configurable search paths.

Do not silently introduce hard-coded absolute
development paths.

## Bytecode Modules

Use the Leaves bytecode loader.

Do not assume that .leafc files must automatically
be included in default module search paths.

If automatic bytecode searching is introduced,
define the search order and source precedence first.

Keep file extension policy separate from actual
binary chunk identification.

## Loading Behavior

Preserve:

- Module resolution order.
- Loaded module caching.
- Preloaded module behavior.
- Loader arguments.
- Loader return values.
- Error aggregation.
- Module name conversion.
- Relevant package configuration behavior.

Do not replace require with a simplistic direct
file execution mechanism.

## Native Modules

Use:

    lvopen_modulename

Inspect native symbol construction and module name
transformation rules.

Preserve supported hierarchical module naming.

Do not assume that replacing dots with underscores
is the complete symbol construction algorithm.

## Dynamic Library Lifetime

Ensure:

- Native code remains loaded while callable.
- Module handles follow established runtime ownership.
- Errors release acquired resources when appropriate.
- Runtime shutdown follows defined cleanup behavior.
- Native functions use compatible calling conventions.

## Windows

Inspect:

- UTF-8 to UTF-16 conversion.
- Native DLL loading.
- DLL import/export configuration.
- Executable-relative search paths.
- Path separators.
- Native error reporting.

## POSIX

Inspect:

- Shared library loading.
- Exported symbol visibility.
- Dynamic loader errors.
- Native module suffixes.
- Platform-specific installation paths.

## Module Initialization

Do not introduce:

- Automatic execution of unrelated startup scripts.
- Unapproved global module state.
- Unapproved package managers.
- External dependency requirements.
- Hidden fallback to legacy Lua modules.

## Verification

Test:

- Simple script modules.
- Nested modules.
- Directory init files.
- Module caching.
- Preloaded modules.
- Missing modules.
- Loader errors.
- Explicit bytecode loading.
- Native module loading.
- Paths containing spaces.
- Unicode paths where supported.
- Environment variable overrides.

## Completion Report

Report:

- Search path changes.
- File extension changes.
- Environment variable changes.
- Native entry symbol changes.
- Platform-specific behavior.
- Loader compatibility implications.
- Test results.
