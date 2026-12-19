# Leaves Platform Specification

## Supported Operating Systems

Primary development:

- Windows.

Additional supported systems:

- Linux.
- macOS.

Initial architecture targets should be verified against
available development and CI environments.

## Platform Source Layout

    src/platform/
      platform.h
      windows/
      posix/
      macos/

Create platform-specific files only when actual
platform differences require them.

## Platform Detection

Operating system detection may use:

    _WIN32
    __APPLE__
    __linux__

Prefer project configuration macros for repeated
platform-dependent conditions.

Examples:

    LV_USE_WINDOWS
    LV_USE_POSIX
    LV_USE_DLOPEN

Do not confuse compiler detection with platform detection.

## Data Models

Common 64-bit data models:

| Type      | Windows LLP64 | Linux LP64 | macOS LP64 |
| --------- | ------------- | ---------- | ---------- |
| int       | 32            | 32         | 32         |
| long      | 32            | 64         | 64         |
| long long | 64            | 64         | 64         |
| pointer   | 64            | 64         | 64         |
| size_t    | 64            | 64         | 64         |

Verify actual implementation requirements.

Use appropriate types:

- size_t for object sizes.
- ptrdiff_t for valid pointer differences.
- uintptr_t only when supported and appropriate.
- lv_Integer for script integer representation.
- lv_Number for script numeric representation.

## Windows Encoding

Windows native APIs commonly use UTF-16.

Relevant APIs include:

- MultiByteToWideChar.
- WideCharToMultiByte.
- GetCommandLineW.
- GetEnvironmentVariableW.
- GetModuleFileNameW.
- CreateFileW.
- LoadLibraryExW.
- GetProcAddress.
- FreeLibrary.

Use the appropriate API for the required file or
library operation.

Do not replace FILE-based interfaces blindly with
Win32 HANDLE-based interfaces.

## Windows Command-Line Arguments

Consider a Unicode-aware executable entry strategy.

Potential design:

- Receive native wide-character arguments.
- Convert arguments to the defined external encoding.
- Pass normalized arguments to the command-line interpreter.

Keep this behavior in the standalone tool.

Do not impose executable entry point requirements
on embedding applications.

## Windows Console

Distinguish:

- Interactive console.
- Redirected standard output.
- Redirected standard input.
- Pipes.
- Binary streams.

Do not force Unicode conversions on arbitrary binary output.

Avoid changing the host process console configuration
from library initialization.

## Windows Filesystem

Test:

    C:\Projects\Leaves\main.leaf

    C:\Users\Example\My Scripts\hello.leaf

    D:\项目\脚本\你好.leaf

    .\scripts\main.leaf

    ..\lib\module.leaf

    \\server\share\main.leaf

Support long paths according to actual Windows configuration
and chosen filesystem API capabilities.

## POSIX Filesystems

POSIX filenames are byte sequences subject to platform rules.

Do not require all filesystem paths to be valid UTF-8.

Preserve native path bytes where appropriate.

## Native Module Loading

Windows:

- LoadLibraryExW or an existing appropriate loader.
- GetProcAddress.
- FreeLibrary.

Linux and macOS where supported:

- dlopen.
- dlsym.
- dlclose.
- dlerror.

Module symbol convention:

    lvopen_example

Preserve module lifetime while exported runtime functions
remain callable.

## Shared Library Visibility

Windows:

    __declspec(dllexport)
    __declspec(dllimport)

Clang and supported Unix toolchains:

    __attribute__((visibility("default")))

These are implementation extensions and should be isolated
behind configuration macros.

## File Extensions

Source:

    .leaf

Bytecode:

    .leafc

Windows native module:

    .dll

Linux native module:

    .so

macOS native module:

    Platform-configured loadable module suffix.

## Module Search Paths

Windows examples:

    .\?.leaf
    .\?\init.leaf
    !\?.leaf
    !\?\init.leaf
    !\lib\?.leaf
    !\lib\?\init.leaf

POSIX examples:

    ./?.leaf
    ./?/init.leaf

Installed paths should derive from project installation
configuration.

Avoid hard-coded developer-specific directories.

## Portability Testing

Test scripts should cover:

- ASCII paths.
- Unicode paths.
- Spaces in filenames.
- Empty arguments.
- Binary file contents.
- Newline handling.
- Native module loading.
- Nonexistent files.
- Error reporting.
- Platform-specific numeric formatting.

Always distinguish expected platform differences from
actual scripting regressions.
