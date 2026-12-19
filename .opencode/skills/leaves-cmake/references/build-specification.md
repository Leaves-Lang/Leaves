# Leaves Build Specification

## Build Tools

Preferred:

- CMake 3.28 or newer.
- Ninja.
- LLVM Clang.
- CTest.

Select actual minimum versions according to required
features and verified toolchain support.

## Root Project Example

```cmake
cmake_minimum_required(VERSION 3.28)

project(
  Leaves
  VERSION 0.1.0
  DESCRIPTION "A lightweight embeddable scripting language"
  LANGUAGES C
)

set(CMAKE_C_STANDARD 23)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

include(GNUInstallDirs)
include(CTest)
```

This is an initial design example, not a complete
source manifest.

## Recommended CMake Modules

    cmake/
      Compiler.cmake
      Features.cmake
      Options.cmake
      Platform.cmake
      Sanitizers.cmake
      Warnings.cmake

## Build Options

```cmake
option(LEAVES_BUILD_STATIC
       "Build the static library" ON)

option(LEAVES_BUILD_SHARED
       "Build the shared library" ON)

option(LEAVES_BUILD_INTERPRETER
       "Build the standalone interpreter" ON)

option(LEAVES_BUILD_COMPILER
       "Build the bytecode compiler" ON)

option(LEAVES_BUILD_TESTS
       "Build the test suite" ON)

option(LEAVES_BUILD_BENCHMARKS
       "Build benchmarks" OFF)

option(LEAVES_BUILD_EXAMPLES
       "Build examples" OFF)

option(LEAVES_ENABLE_ASAN
       "Enable AddressSanitizer" OFF)

option(LEAVES_ENABLE_UBSAN
       "Enable UndefinedBehaviorSanitizer" OFF)

option(LEAVES_ENABLE_LTO
       "Enable link-time optimization" OFF)
```

Validate incompatible combinations.

If a command-line tool requires private runtime symbols,
link an appropriate internal or static target rather
than unnecessarily exporting private DLL symbols.

## Target Properties

```cmake
set_target_properties(leaves_cli PROPERTIES
  OUTPUT_NAME leaves
  C_STANDARD 23
  C_STANDARD_REQUIRED YES
  C_EXTENSIONS NO
)
```

```cmake
set_target_properties(leaves_compiler PROPERTIES
  OUTPUT_NAME leavesc
)
```

## Include Directories

```cmake
target_include_directories(leaves_static
  PUBLIC
    $<BUILD_INTERFACE:${PROJECT_SOURCE_DIR}/include>
    $<INSTALL_INTERFACE:include>
  PRIVATE
    ${PROJECT_SOURCE_DIR}/src
    ${PROJECT_BINARY_DIR}/generated
)
```

## Windows Artifact Names

Shared library:

```cmake
set_target_properties(leaves_shared PROPERTIES
  OUTPUT_NAME leaves
)
```

Static library:

```cmake
if(WIN32)
  set_target_properties(leaves_static PROPERTIES
    OUTPUT_NAME leaves_static
  )
else()
  set_target_properties(leaves_static PROPERTIES
    OUTPUT_NAME leaves
  )
endif()
```

Account for the Windows DLL import library.

## Feature Detection

Example:

```cmake
include(CheckCSourceCompiles)

check_c_source_compiles([=[
  int main(void) {
    constexpr int n = 32;
    static_assert(n == 32);
    void *p = nullptr;
    return p != nullptr;
  }
]=] LEAVES_HAS_C23_BASE)
```

Checked arithmetic:

```cmake
check_c_source_compiles([=[
  #include <stddef.h>
  #include <stdckdint.h>

  int main(void) {
    size_t result;
    return ckd_mul(&result, (size_t)2, (size_t)4);
  }
]=] LEAVES_HAS_STDCKDINT)
```

Standard bit operations:

```cmake
check_c_source_compiles([=[
  #include <stdbit.h>

  int main(void) {
    return stdc_count_ones(7u) != 3;
  }
]=] LEAVES_HAS_STDBIT)
```

Compile-time feature tests establish availability,
not full semantic correctness.

Use runtime tests for behavior where appropriate.

## Warning Profiles

Clang with a GNU-style frontend:

    -Wall
    -Wextra
    -Wpedantic
    -Wstrict-prototypes
    -Wmissing-prototypes

Optional audit flags:

    -Wconversion
    -Wsign-conversion
    -Wshadow
    -Wcast-qual
    -Wundef

Detect supported options.

Do not force these flags onto all toolchain frontends.

## Prohibited Default Flags

    -ffast-math
    -Ofast
    -march=native

Do not use the following as unexplained global workarounds:

    -fwrapv
    -fno-strict-aliasing

## Build Presets

Recommended configuration names:

    windows-clang-debug
    windows-clang-release
    windows-clang-asan

    linux-clang-debug
    linux-clang-release
    linux-clang-asan
    linux-clang-ubsan

    macos-clang-debug
    macos-clang-release
    macos-clang-asan
    macos-clang-ubsan

Only publish presets that have valid configurations.

## Windows Commands

```powershell
cmake --preset windows-clang-debug
cmake --build --preset windows-clang-debug
ctest --preset windows-clang-debug
```

```powershell
cmake --preset windows-clang-release
cmake --build --preset windows-clang-release
ctest --preset windows-clang-release
```

## Output Directories

    out/
      build/
        windows-clang-debug/
        windows-clang-release/
      install/
      reference/
      benchmarks/

## Object Library Policy

Object libraries may be useful for avoiding duplicate
compilation.

However, shared and static targets may require different:

- Export definitions.
- Position-independent code.
- Visibility settings.
- Runtime library configuration.

Do not share object files across incompatible
compilation configurations.
