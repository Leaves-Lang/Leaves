# C23 Feature Reference

## Standard

ISO/IEC 9899:2024

Common name:

    C23

Standard version macro:

    __STDC_VERSION__ >= 202311L

Preferred compiler mode:

    -std=c23

CMake:

    C_STANDARD 23
    C_STANDARD_REQUIRED YES
    C_EXTENSIONS NO

Do not assume that selecting C23 mode guarantees
complete language and library support.

## Feature Policy

| Feature                | Default policy                     |
| ---------------------- | ---------------------------------- |
| bool                   | Prefer                             |
| true / false           | Prefer                             |
| nullptr                | Prefer for internal pointers       |
| constexpr objects      | Prefer where appropriate           |
| static_assert          | Strongly prefer                    |
| alignas                | Use when required                  |
| alignof                | Prefer                             |
| [[nodiscard]]          | Selective                          |
| [[maybe_unused]]       | Selective                          |
| [[noreturn]]           | Verified contracts only            |
| [[fallthrough]]        | Prefer for intentional fallthrough |
| typeof                 | Selective                          |
| typeof_unqual          | Selective                          |
| auto                   | Limited                            |
| Empty initialization   | Prefer when equivalent             |
| Fixed underlying enums | Selective                          |
| Binary literals        | Useful for bit flags               |
| Digit separators       | Useful for large constants         |
| stdckdint.h            | Feature detection required         |
| stdbit.h               | Feature detection required         |
| \_BitInt               | Avoid in core layouts initially    |
| Decimal floating types | Not required                       |

## Boolean Types

C23 provides bool, true, and false as language keywords.

Do not rely on legacy macro definitions for new code.

## Null Pointers

C23 provides nullptr.

Use where a null pointer value is intended.

Do not assume nullptr_t behaves identically to int or
to every pointer type in generic and variadic contexts.

## constexpr

C23 constexpr declares constant objects.

It does not provide C++-style constexpr functions.

Example:

    constexpr unsigned initialcapacity = 32u;

Do not use constexpr as a replacement for macros
required by #if or token construction.

## Static Assertions

Example:

    static_assert(sizeof(unsigned int) >= 4,
                  "unsigned int is too small");

Assertions should express an actual implementation
requirement rather than an arbitrary preference.

## Alignment

Example:

    alignof(TValue)

Do not increase alignment simply because a wider
alignment appears faster.

Account for runtime allocation guarantees.

## Attributes

Standard attribute availability may be detected using
\_\_has_c_attribute when supported.

Examples:

    [[nodiscard]]
    [[maybe_unused]]
    [[noreturn]]
    [[fallthrough]]

Do not use a compiler attribute when an equivalent
supported standard attribute is appropriate.

## Fixed Underlying Enums

Example:

    enum ValueKind : unsigned char {
      KIND_NONE,
      KIND_INTEGER,
      KIND_FLOAT
    };

Check:

- Representable enumerator range.
- Integer promotions.
- ABI.
- Layout.
- Serialization.
- Existing tagged value representation.

## Integer Arithmetic

C23 standardized additional arithmetic facilities.

Signed integer overflow remains undefined behavior.

Unsigned arithmetic remains appropriate when intentional
modular arithmetic is required.

Do not assume that two's complement representation
makes all signed overflow valid.

## Checked Integer Arithmetic

Header:

    <stdckdint.h>

Facilities:

    ckd_add
    ckd_sub
    ckd_mul

Use for checked internal size calculations.

Do not substitute checked arithmetic for intentional
Lua integer arithmetic.

## Bit Utilities

Header:

    <stdbit.h>

Examples:

    stdc_leading_zeros
    stdc_trailing_zeros
    stdc_count_ones
    stdc_bit_width
    stdc_bit_floor
    stdc_bit_ceil
    stdc_has_single_bit

Inspect the exact standard contract and available
implementation before adopting a function.

## Important C23 Migration Issues

Review old source code for:

- Identifiers that became language keywords.
- Legacy non-prototype function declarations.
- Removed old-style function definitions.
- Legacy bool macros.
- Legacy static_assert macros.
- Legacy NULL assumptions.
- Compiler compatibility wrappers.
- Uses of auto as a storage class.

Do not rely on C++ semantics when writing C23.
