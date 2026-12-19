cmake_minimum_required(VERSION 3.31)

project(
  Leaves
  VERSION 0.1.0
  DESCRIPTION "A lightweight embeddable scripting language"
  LANGUAGES C
)

# ============================================================
# Project configuration
# ============================================================

set(CMAKE_C_STANDARD 23)
set(CMAKE_C_STANDARD_REQUIRED ON)
set(CMAKE_C_EXTENSIONS OFF)

set(CMAKE_EXPORT_COMPILE_COMMANDS ON)

set_property(GLOBAL PROPERTY USE_FOLDERS ON)

if(CMAKE_SOURCE_DIR STREQUAL CMAKE_BINARY_DIR)
  message(FATAL_ERROR
    "In-source builds are not supported. "
    "Use an isolated build directory."
  )
endif()

if(NOT CMAKE_CONFIGURATION_TYPES AND NOT CMAKE_BUILD_TYPE)
  set(
    CMAKE_BUILD_TYPE Debug
    CACHE STRING "Build configuration"
    FORCE
  )
endif()

include(GNUInstallDirs)
include(CheckCSourceCompiles)
include(CheckCCompilerFlag)
include(CheckIPOSupported)

# ============================================================
# Project options
# ============================================================

option(
  LEAVES_BOOTSTRAP_ONLY
  "Check the toolchain without building runtime targets"
  OFF
)

option(
  LEAVES_BUILD_STATIC
  "Build the static Leaves runtime"
  ON
)

option(
  LEAVES_BUILD_SHARED
  "Build the shared Leaves runtime"
  OFF
)

option(
  LEAVES_BUILD_INTERPRETER
  "Build the Leaves interpreter"
  ON
)

option(
  LEAVES_BUILD_COMPILER
  "Build the Leaves bytecode compiler"
  ON
)

option(
  LEAVES_BUILD_TESTS
  "Build the Leaves test suite"
  ON
)

option(
  LEAVES_BUILD_BENCHMARKS
  "Build the Leaves benchmarks"
  OFF
)

option(
  LEAVES_BUILD_EXAMPLES
  "Build the Leaves examples"
  OFF
)

option(
  LEAVES_ENABLE_WARNINGS
  "Enable compiler warnings"
  ON
)

option(
  LEAVES_ENABLE_STRICT_WARNINGS
  "Enable additional diagnostic warnings"
  OFF
)

option(
  LEAVES_WARNINGS_AS_ERRORS
  "Treat compiler warnings as errors"
  OFF
)

option(
  LEAVES_ENABLE_ASAN
  "Enable AddressSanitizer"
  OFF
)

option(
  LEAVES_ENABLE_UBSAN
  "Enable UndefinedBehaviorSanitizer"
  OFF
)

option(
  LEAVES_ENABLE_LTO
  "Enable interprocedural optimization"
  OFF
)

option(
  LEAVES_ENABLE_INSTALL
  "Enable installation targets"
  ON
)

# ============================================================
# Directory configuration
# ============================================================

set(LEAVES_INCLUDE_DIR
  "${PROJECT_SOURCE_DIR}/include"
)

set(LEAVES_SOURCE_DIR
  "${PROJECT_SOURCE_DIR}/src"
)

set(LEAVES_TOOLS_DIR
  "${PROJECT_SOURCE_DIR}/tools"
)

set(LEAVES_GENERATED_DIR
  "${PROJECT_BINARY_DIR}/generated"
)

set(CMAKE_RUNTIME_OUTPUT_DIRECTORY
  "${PROJECT_BINARY_DIR}/bin"
)

set(CMAKE_LIBRARY_OUTPUT_DIRECTORY
  "${PROJECT_BINARY_DIR}/lib"
)

set(CMAKE_ARCHIVE_OUTPUT_DIRECTORY
  "${PROJECT_BINARY_DIR}/lib"
)

file(MAKE_DIRECTORY "${LEAVES_GENERATED_DIR}")

# ============================================================
# Compiler information
# ============================================================

message(STATUS "")
message(STATUS "Leaves ${PROJECT_VERSION}")
message(STATUS "----------------------------------------")
message(STATUS "System:       ${CMAKE_SYSTEM_NAME}")
message(STATUS "Architecture: ${CMAKE_SYSTEM_PROCESSOR}")
message(STATUS "Compiler:     ${CMAKE_C_COMPILER_ID}")
message(STATUS "Version:      ${CMAKE_C_COMPILER_VERSION}")
message(STATUS "Frontend:     ${CMAKE_C_COMPILER_FRONTEND_VARIANT}")
message(STATUS "Generator:    ${CMAKE_GENERATOR}")
message(STATUS "Build type:   ${CMAKE_BUILD_TYPE}")
message(STATUS "C standard:   C${CMAKE_C_STANDARD}")
message(STATUS "----------------------------------------")
message(STATUS "")

if(NOT CMAKE_C_COMPILER_ID MATCHES "^(Clang|AppleClang)$")
  message(WARNING
    "LLVM Clang is the primary Leaves compiler. "
    "Other compilers are not currently verified."
  )
endif()

# ============================================================
# C23 language feature checks
# ============================================================

check_c_source_compiles([=[
  #if !defined(__STDC_VERSION__) || __STDC_VERSION__ < 202311L
  #error "A conforming C23 language mode is required"
  #endif

  int main(void) {
    bool enabled = true;
    void *ptr = nullptr;

    constexpr unsigned capacity = 32u;

    static_assert(capacity == 32u);
    static_assert(alignof(int) > 0);

    return enabled && ptr == nullptr ? 0 : 1;
  }
]=] LEAVES_HAS_C23_BASE)

if(NOT LEAVES_HAS_C23_BASE)
  message(FATAL_ERROR
    "The selected compiler does not provide the required "
    "C23 language facilities. Use a newer supported Clang "
    "toolchain and inspect CMakeConfigureLog.yaml."
  )
endif()

check_c_source_compiles([=[
  int main(void) {
    int x = 1;
    typeof(x) y = x;
    typeof_unqual(x) z = y;
    return z - 1;
  }
]=] LEAVES_HAS_TYPEOF)

check_c_source_compiles([=[
  int main(void) {
    auto value = 42;
    return value != 42;
  }
]=] LEAVES_HAS_AUTO)

check_c_source_compiles([=[
  struct Config {
    int value;
  };

  int main(void) {
    struct Config config = {};
    return config.value;
  }
]=] LEAVES_HAS_EMPTY_INITIALIZER)

check_c_source_compiles([=[
  enum Kind : unsigned char {
    KIND_FIRST,
    KIND_SECOND
  };

  int main(void) {
    enum Kind kind = KIND_FIRST;
    return kind;
  }
]=] LEAVES_HAS_FIXED_ENUM)

check_c_source_compiles([=[
  #if !defined(__has_c_attribute)
  #error "Attribute detection unavailable"
  #endif

  #if !__has_c_attribute(nodiscard)
  #error "nodiscard unavailable"
  #endif

  [[nodiscard]]
  static int result(void) {
    return 0;
  }

  int main(void) {
    return result();
  }
]=] LEAVES_HAS_NODISCARD)

# ============================================================
# C23 standard library feature checks
# ============================================================

check_c_source_compiles([=[
  #include <stddef.h>
  #include <stdckdint.h>

  int main(void) {
    size_t result;

    return ckd_mul(&result, (size_t)8, (size_t)16);
  }
]=] LEAVES_HAS_STDCKDINT)

check_c_source_compiles([=[
  #include <stdbit.h>

  int main(void) {
    return stdc_count_ones(7u) != 3;
  }
]=] LEAVES_HAS_STDBIT)

# ============================================================
# Toolchain feature summary
# ============================================================

message(STATUS "")
message(STATUS "Leaves C23 feature support")
message(STATUS "----------------------------------------")
message(STATUS "C23 baseline:      ${LEAVES_HAS_C23_BASE}")
message(STATUS "typeof:            ${LEAVES_HAS_TYPEOF}")
message(STATUS "auto:              ${LEAVES_HAS_AUTO}")
message(STATUS "Empty initializer: ${LEAVES_HAS_EMPTY_INITIALIZER}")
message(STATUS "Fixed enums:       ${LEAVES_HAS_FIXED_ENUM}")
message(STATUS "nodiscard:         ${LEAVES_HAS_NODISCARD}")
message(STATUS "stdckdint.h:       ${LEAVES_HAS_STDCKDINT}")
message(STATUS "stdbit.h:          ${LEAVES_HAS_STDBIT}")
message(STATUS "----------------------------------------")
message(STATUS "")

# ============================================================
# Bootstrap mode
# ============================================================

if(LEAVES_BOOTSTRAP_ONLY)
  message(STATUS "Leaves bootstrap configuration completed.")
  message(STATUS "Runtime targets are intentionally disabled.")
  return()
endif()

# ============================================================
# Option validation
# ============================================================

if(NOT LEAVES_BUILD_STATIC AND NOT LEAVES_BUILD_SHARED)
  message(FATAL_ERROR
    "At least one Leaves runtime library must be enabled."
  )
endif()

if(LEAVES_BUILD_COMPILER AND NOT LEAVES_BUILD_STATIC)
  message(FATAL_ERROR
    "The initial Leaves bytecode compiler requires "
    "the static runtime library for private interfaces."
  )
endif()

# ============================================================
# Public compile configuration
# ============================================================

add_library(leaves_config INTERFACE)

add_library(Leaves::Config ALIAS leaves_config)

target_include_directories(leaves_config
  INTERFACE
    $<BUILD_INTERFACE:${LEAVES_INCLUDE_DIR}>
    $<INSTALL_INTERFACE:${CMAKE_INSTALL_INCLUDEDIR}>
)

# ============================================================
# Private compile configuration
# ============================================================

add_library(leaves_options INTERFACE)

target_compile_features(leaves_options
  INTERFACE
    c_std_23
)

target_include_directories(leaves_options
  INTERFACE
    "${LEAVES_SOURCE_DIR}"
    "${LEAVES_GENERATED_DIR}"
)

target_compile_definitions(leaves_options
  INTERFACE
    LEAVES_HAS_STDCKDINT=$<BOOL:${LEAVES_HAS_STDCKDINT}>
    LEAVES_HAS_STDBIT=$<BOOL:${LEAVES_HAS_STDBIT}>
    LEAVES_HAS_TYPEOF=$<BOOL:${LEAVES_HAS_TYPEOF}>
    LEAVES_HAS_AUTO=$<BOOL:${LEAVES_HAS_AUTO}>
    LEAVES_HAS_FIXED_ENUM=$<BOOL:${LEAVES_HAS_FIXED_ENUM}>
    LEAVES_HAS_NODISCARD=$<BOOL:${LEAVES_HAS_NODISCARD}>
    LEAVES_HAS_EMPTY_INITIALIZER=$<BOOL:${LEAVES_HAS_EMPTY_INITIALIZER}>
)

# ============================================================
# Compiler diagnostics
# ============================================================

if(LEAVES_ENABLE_WARNINGS)

  if(CMAKE_C_COMPILER_FRONTEND_VARIANT STREQUAL "MSVC")

    target_compile_options(leaves_options
      INTERFACE
        /W4
        /utf-8
    )

    if(LEAVES_WARNINGS_AS_ERRORS)
      target_compile_options(leaves_options INTERFACE /WX)
    endif()

  elseif(CMAKE_C_COMPILER_ID MATCHES "Clang|GNU")

    target_compile_options(leaves_options
      INTERFACE
        -Wall
        -Wextra
        -Wpedantic
        -Wstrict-prototypes
        -Wmissing-prototypes
    )

    if(LEAVES_ENABLE_STRICT_WARNINGS)
      target_compile_options(leaves_options
        INTERFACE
          -Wconversion
          -Wsign-conversion
          -Wshadow
          -Wcast-qual
          -Wundef
          -Wformat=2
      )
    endif()

    if(LEAVES_WARNINGS_AS_ERRORS)
      target_compile_options(leaves_options INTERFACE -Werror)
    endif()

  endif()

endif()

# ============================================================
# Platform configuration
# ============================================================

add_library(leaves_platform INTERFACE)

if(WIN32)

  target_compile_definitions(leaves_platform
    INTERFACE
      LEAVES_PLATFORM_WINDOWS=1
      WIN32_LEAN_AND_MEAN
      NOMINMAX
  )

elseif(APPLE)

  target_compile_definitions(leaves_platform
    INTERFACE
      LEAVES_PLATFORM_MACOS=1
      LEAVES_PLATFORM_POSIX=1
  )

elseif(CMAKE_SYSTEM_NAME STREQUAL "Linux")

  target_compile_definitions(leaves_platform
    INTERFACE
      LEAVES_PLATFORM_LINUX=1
      LEAVES_PLATFORM_POSIX=1
  )

else()

  message(WARNING
    "This target operating system has not been verified."
  )

endif()

if(UNIX)
  target_link_libraries(leaves_platform
    INTERFACE
      m
      ${CMAKE_DL_LIBS}
  )
endif()

# ============================================================
# Sanitizers
# ============================================================

if(LEAVES_ENABLE_ASAN OR LEAVES_ENABLE_UBSAN)

  if(CMAKE_C_COMPILER_FRONTEND_VARIANT STREQUAL "MSVC")
    message(FATAL_ERROR
      "The current sanitizer configuration requires "
      "a GNU-compatible Clang frontend."
    )
  endif()

  if(NOT CMAKE_C_COMPILER_ID MATCHES "Clang|GNU")
    message(FATAL_ERROR
      "The selected compiler has no configured sanitizer support."
    )
  endif()

  set(LEAVES_SANITIZERS "")

  if(LEAVES_ENABLE_ASAN)
    list(APPEND LEAVES_SANITIZERS address)
  endif()

  if(LEAVES_ENABLE_UBSAN)
    list(APPEND LEAVES_SANITIZERS undefined)
  endif()

  list(JOIN LEAVES_SANITIZERS "," LEAVES_SANITIZER_LIST)

  set(LEAVES_SANITIZER_FLAG
    "-fsanitize=${LEAVES_SANITIZER_LIST}"
  )

  block()
    set(CMAKE_REQUIRED_FLAGS "${LEAVES_SANITIZER_FLAG}")
    set(CMAKE_REQUIRED_LINK_OPTIONS "${LEAVES_SANITIZER_FLAG}")

    unset(LEAVES_SANITIZER_SUPPORTED CACHE)

    check_c_source_compiles([=[
      int main(void) {
        return 0;
      }
    ]=] LEAVES_SANITIZER_SUPPORTED)

    if(NOT LEAVES_SANITIZER_SUPPORTED)
      message(FATAL_ERROR
        "Requested sanitizer configuration is unavailable: "
        "${LEAVES_SANITIZER_LIST}"
      )
    endif()
  endblock()

  target_compile_options(leaves_options
    INTERFACE
      ${LEAVES_SANITIZER_FLAG}
      -fno-omit-frame-pointer
  )

  target_link_options(leaves_options
    INTERFACE
      ${LEAVES_SANITIZER_FLAG}
  )

endif()

# ============================================================
# Link-time optimization
# ============================================================

if(LEAVES_ENABLE_LTO)

  check_ipo_supported(
    RESULT LEAVES_IPO_SUPPORTED
    OUTPUT LEAVES_IPO_ERROR
    LANGUAGES C
  )

  if(NOT LEAVES_IPO_SUPPORTED)
    message(FATAL_ERROR
      "LTO is not supported: ${LEAVES_IPO_ERROR}"
    )
  endif()

endif()

# ============================================================
# Source manifests
# ============================================================

set(LEAVES_CORE_SOURCES
  src/core/charclass.c
  src/core/function.c
  src/core/metamethod.c
  src/core/object.c
  src/core/state.c
  src/core/lv_string.c
  src/core/table.c
)

set(LEAVES_MEMORY_SOURCES
  src/memory/allocator.c
  src/memory/gc.c
)

set(LEAVES_COMPILER_SOURCES
  src/compiler/codegen.c
  src/compiler/dump.c
  src/compiler/lexer.c
  src/compiler/opcode.c
  src/compiler/parser.c
  src/compiler/stream.c
  src/compiler/undump.c
)

set(LEAVES_VM_SOURCES
  src/vm/debug.c
  src/vm/execution.c
  src/vm/vm.c
)

set(LEAVES_API_SOURCES
  src/api/api.c
  src/api/auxiliary.c
)

set(LEAVES_STDLIB_SOURCES
  src/stdlib/base.c
  src/stdlib/coroutine.c
  src/stdlib/debuglib.c
  src/stdlib/init.c
  src/stdlib/io.c
  src/stdlib/mathlib.c
  src/stdlib/os.c
  src/stdlib/package.c
  src/stdlib/stringlib.c
  src/stdlib/tablelib.c
  src/stdlib/utf8.c
)

# Add platform-specific implementation files here
# after their migration has been completed.

set(LEAVES_PLATFORM_SOURCES)

set(LEAVES_RUNTIME_SOURCES
  ${LEAVES_CORE_SOURCES}
  ${LEAVES_MEMORY_SOURCES}
  ${LEAVES_COMPILER_SOURCES}
  ${LEAVES_VM_SOURCES}
  ${LEAVES_API_SOURCES}
  ${LEAVES_STDLIB_SOURCES}
  ${LEAVES_PLATFORM_SOURCES}
)

set(LEAVES_PUBLIC_HEADERS
  include/leaves/leaves.h
  include/leaves/leavesaux.h
  include/leaves/leavesconf.h
  include/leaves/leaveslib.h
  include/leaves/leavesver.h
)

# ============================================================
# Validate source availability
# ============================================================

set(LEAVES_REQUIRED_FILES
  ${LEAVES_RUNTIME_SOURCES}
  ${LEAVES_PUBLIC_HEADERS}
)

if(LEAVES_BUILD_INTERPRETER)
  list(APPEND LEAVES_REQUIRED_FILES tools/leaves/main.c)
endif()

if(LEAVES_BUILD_COMPILER)
  list(APPEND LEAVES_REQUIRED_FILES tools/leavesc/main.c)
endif()

set(LEAVES_MISSING_FILES)

foreach(LEAVES_FILE IN LISTS LEAVES_REQUIRED_FILES)
  if(NOT EXISTS "${PROJECT_SOURCE_DIR}/${LEAVES_FILE}")
    list(APPEND LEAVES_MISSING_FILES "${LEAVES_FILE}")
  endif()
endforeach()

if(LEAVES_MISSING_FILES)

  list(JOIN LEAVES_MISSING_FILES "\n  " LEAVES_MISSING_TEXT)

  message(FATAL_ERROR
    "The Leaves source migration is incomplete.\n"
    "Missing required files:\n"
    "  ${LEAVES_MISSING_TEXT}\n\n"
    "Use LEAVES_BOOTSTRAP_ONLY=ON to check the toolchain."
  )

endif()

# ============================================================
# Common target configuration
# ============================================================

function(leaves_configure_target target)

  set_target_properties(${target} PROPERTIES
    C_STANDARD 23
    C_STANDARD_REQUIRED YES
    C_EXTENSIONS NO
  )

  target_link_libraries(${target}
    PRIVATE
      leaves_options
      leaves_platform
  )

  if(LEAVES_ENABLE_LTO)
    set_property(
      TARGET ${target}
      PROPERTY INTERPROCEDURAL_OPTIMIZATION TRUE
    )
  endif()

endfunction()

# ============================================================
# Static runtime
# ============================================================

if(LEAVES_BUILD_STATIC)

  add_library(leaves_static STATIC
    ${LEAVES_RUNTIME_SOURCES}
    ${LEAVES_PUBLIC_HEADERS}
  )

  add_library(Leaves::Static ALIAS leaves_static)

  leaves_configure_target(leaves_static)

  target_link_libraries(leaves_static
    PUBLIC
      leaves_config
  )

  target_compile_definitions(leaves_static
    PRIVATE
      LEAVES_BUILDING_RUNTIME=1
  )

  set_target_properties(leaves_static PROPERTIES
    POSITION_INDEPENDENT_CODE ON
    FOLDER "Libraries"
  )

  if(WIN32)
    set_target_properties(leaves_static PROPERTIES
      OUTPUT_NAME leaves_static
    )
  else()
    set_target_properties(leaves_static PROPERTIES
      OUTPUT_NAME leaves
    )
  endif()

endif()

# ============================================================
# Shared runtime
# ============================================================

if(LEAVES_BUILD_SHARED)

  add_library(leaves_shared SHARED
    ${LEAVES_RUNTIME_SOURCES}
    ${LEAVES_PUBLIC_HEADERS}
  )

  add_library(Leaves::Shared ALIAS leaves_shared)

  leaves_configure_target(leaves_shared)

  target_link_libraries(leaves_shared
    PUBLIC
      leaves_config
  )

  target_compile_definitions(leaves_shared
    PUBLIC
      LEAVES_SHARED=1
    PRIVATE
      LEAVES_BUILDING_RUNTIME=1
  )

  set_target_properties(leaves_shared PROPERTIES
    OUTPUT_NAME leaves
    VERSION ${PROJECT_VERSION}
    SOVERSION ${PROJECT_VERSION_MAJOR}
    FOLDER "Libraries"
  )

endif()

# ============================================================
# Standalone interpreter
# ============================================================

if(LEAVES_BUILD_INTERPRETER)

  add_executable(leaves_cli
    tools/leaves/main.c
  )

  leaves_configure_target(leaves_cli)

  if(LEAVES_BUILD_SHARED)
    target_link_libraries(leaves_cli PRIVATE leaves_shared)
  else()
    target_link_libraries(leaves_cli PRIVATE leaves_static)
  endif()

  set_target_properties(leaves_cli PROPERTIES
    OUTPUT_NAME leaves
    FOLDER "Tools"
  )

endif()

# ============================================================
# Standalone bytecode compiler
# ============================================================

if(LEAVES_BUILD_COMPILER)

  add_executable(leaves_compiler
    tools/leavesc/main.c
  )

  leaves_configure_target(leaves_compiler)

  target_link_libraries(leaves_compiler
    PRIVATE
      leaves_static
  )

  set_target_properties(leaves_compiler PROPERTIES
    OUTPUT_NAME leavesc
    FOLDER "Tools"
  )

endif()

# ============================================================
# Tests
# ============================================================

if(LEAVES_BUILD_TESTS)

  enable_testing()

  if(EXISTS "${PROJECT_SOURCE_DIR}/tests/CMakeLists.txt")
    add_subdirectory(tests)
  else()
    message(WARNING
      "LEAVES_BUILD_TESTS is enabled, "
      "but tests/CMakeLists.txt does not exist yet."
    )
  endif()

endif()

# ============================================================
# Benchmarks
# ============================================================

if(LEAVES_BUILD_BENCHMARKS)
  add_subdirectory(benchmarks)
endif()

# ============================================================
# Examples
# ============================================================

if(LEAVES_BUILD_EXAMPLES)
  add_subdirectory(examples)
endif()

# ============================================================
# Installation
# ============================================================

if(LEAVES_ENABLE_INSTALL)

  if(TARGET leaves_static)
    install(
      TARGETS leaves_static
      ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    )
  endif()

  if(TARGET leaves_shared)
    install(
      TARGETS leaves_shared
      RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
      LIBRARY DESTINATION ${CMAKE_INSTALL_LIBDIR}
      ARCHIVE DESTINATION ${CMAKE_INSTALL_LIBDIR}
    )
  endif()

  if(TARGET leaves_cli)
    install(
      TARGETS leaves_cli
      RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    )
  endif()

  if(TARGET leaves_compiler)
    install(
      TARGETS leaves_compiler
      RUNTIME DESTINATION ${CMAKE_INSTALL_BINDIR}
    )
  endif()

  install(
    FILES ${LEAVES_PUBLIC_HEADERS}
    DESTINATION "${CMAKE_INSTALL_INCLUDEDIR}/leaves"
  )

  install(
    FILES
      "${PROJECT_SOURCE_DIR}/LICENSE"
      "${PROJECT_SOURCE_DIR}/NOTICE"
    DESTINATION "${CMAKE_INSTALL_DATADIR}/licenses/Leaves"
  )

endif()

# ============================================================
# Configuration summary
# ============================================================

message(STATUS "")
message(STATUS "Leaves build configuration")
message(STATUS "----------------------------------------")
message(STATUS "Static runtime:   ${LEAVES_BUILD_STATIC}")
message(STATUS "Shared runtime:   ${LEAVES_BUILD_SHARED}")
message(STATUS "Interpreter:      ${LEAVES_BUILD_INTERPRETER}")
message(STATUS "Compiler:         ${LEAVES_BUILD_COMPILER}")
message(STATUS "Tests:            ${LEAVES_BUILD_TESTS}")
message(STATUS "Benchmarks:       ${LEAVES_BUILD_BENCHMARKS}")
message(STATUS "Examples:         ${LEAVES_BUILD_EXAMPLES}")
message(STATUS "ASan:             ${LEAVES_ENABLE_ASAN}")
message(STATUS "UBSan:            ${LEAVES_ENABLE_UBSAN}")
message(STATUS "LTO:              ${LEAVES_ENABLE_LTO}")
message(STATUS "Installation:     ${LEAVES_ENABLE_INSTALL}")
message(STATUS "Install prefix:   ${CMAKE_INSTALL_PREFIX}")
message(STATUS "----------------------------------------")
message(STATUS "")
