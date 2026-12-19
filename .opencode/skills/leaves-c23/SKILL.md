---
name: leaves-c23
description: Implement and modernize Leaves runtime and compiler code using ISO C23, including language features, typed constants, compile-time assertions, standard attributes, checked arithmetic, type-safe helpers, and removal of verified obsolete compatibility code.
---

# Leaves C23 Development

## Objective

Use ISO/IEC 9899:2024 (C23) to improve the correctness,
clarity, type safety, and maintainability of Leaves.

Do not modernize syntax without understanding semantics.

## References

Read as needed:

- references/c23-features.md
- references/modernization-patterns.md

Use the leaves-code-style skill for formatting rules.

Use the leaves-cmake skill for feature detection.

## Language Policy

The implementation language is C23.

Do not introduce:

- C++.
- GNU C as a required language dialect.
- Mandatory compiler extensions.
- Unnecessary compatibility with obsolete C standards.

Prefer standard language facilities.

Use implementation extensions only when explicitly
justified by portability or measured performance.

## Inspection Before Editing

Inspect:

1. Source definitions.
2. Relevant headers.
3. Existing macro expansions.
4. Call sites.
5. Integer and pointer types.
6. Active build configuration.
7. Compiler support.
8. Runtime invariants.

## Boolean Types

Prefer bool for internal values that represent
strictly true or false.

Use true and false for boolean values.

Do not convert:

- Error codes.
- Status values.
- Counts.
- Bit masks.
- Tri-state results.
- Comparison results requiring negative values.
- API results whose exact integer form matters.

Review ABI-sensitive fields separately.

## Null Pointers

Prefer nullptr for new internal pointer null values
when supported by the configured compiler.

Review carefully:

- Variadic arguments.
- Generic selections.
- Preprocessor macros.
- Public headers.
- C++ interoperability.

Do not replace integer zero mechanically.

## Typed Constants

Consider constexpr for immutable typed constants.

Verify:

- Required constant-expression behavior.
- Object type.
- Linkage.
- Storage duration.
- Addressability.
- Preprocessor dependencies.
- Integer promotion behavior.

Keep macros required by preprocessing operations.

Do not assume C23 supports constexpr functions.

## Compile-Time Assertions

Use static_assert for genuine compile-time invariants.

Useful candidates:

- Instruction width.
- Field layout constraints.
- Integer width assumptions.
- Configuration restrictions.
- Array size relationships.
- Alignment requirements.
- Value range assumptions.

Preserve runtime assertions for runtime invariants.

## Standard Attributes

Consider:

- [[nodiscard]]
- [[maybe_unused]]
- [[fallthrough]]
- [[noreturn]]

Verify:

- Actual compiler support.
- Correct declaration placement.
- Existing function contracts.
- Downstream diagnostics.

Do not add [[noreturn]] to a function that may return.

Do not add [[nodiscard]] indiscriminately.

## Type Inference

Use auto sparingly.

Prefer explicit types when they communicate:

- Numeric width.
- Signedness.
- Lua numeric representation.
- Pointer qualification.
- Ownership.
- Object representation.

Use typeof and typeof_unqual only when they simplify
otherwise repetitive or fragile type expressions.

## Initialization

Consider:

- Empty initialization.
- Designated initializers.
- Explicit aggregate initialization.

Preserve initialization semantics.

Do not replace byte-wise initialization without
understanding object representation requirements.

## Checked Arithmetic

Consider <stdckdint.h> for:

- Allocation sizes.
- Buffer sizes.
- Array growth calculations.
- Capacity calculations.

Use feature detection.

Do not change language-level Lua integer wraparound
into checked arithmetic.

Preserve existing allocation failure behavior.

## Standard Bit Utilities

Consider <stdbit.h> when available.

Verify:

- Operand types.
- Integer widths.
- Zero-input behavior.
- Bit numbering.
- Signedness.
- Existing edge-case semantics.

## Macro Modernization

Consider static inline functions for macros that:

- Have stable argument types.
- Have stable return types.
- Do not produce lvalues.
- Do not require lazy evaluation.
- Do not depend on caller scope.
- Do not perform caller-local control flow.
- Do not require preprocessing.

Inspect every relevant call site.

Preserve:

- Evaluation count.
- Evaluation order requirements.
- Integer promotions.
- Assertion behavior.
- Constant-expression behavior.
- Side effects.

Do not replace all macros automatically.

## Legacy Compatibility Removal

Compatibility branches may be removed when:

1. Their original purpose is understood.
2. No supported platform requires them.
3. No active build configuration depends on them.
4. An equivalent modern implementation exists where needed.
5. Affected builds have been verified.

Do not confuse operating-system portability with
obsolete language compatibility.

## Runtime-sensitive Rules

Do not mechanically change:

- TValue.
- GCObject.
- Stack pointers.
- Tagged unions.
- Instruction representation.
- Numeric conversion helpers.
- Hashing arithmetic.
- GC color relationships.
- Error handling.
- setjmp and longjmp behavior.

Do not introduce restrict unless the aliasing contract
is understood and demonstrably valid.

Do not enable unsafe floating-point transformations.

## Validation

After implementation:

1. Compile affected targets.
2. Inspect new diagnostics.
3. Run applicable tests.
4. Compare reference behavior.
5. Measure hot paths when appropriate.
6. Review semantics-sensitive changes.

## Completion Report

Report:

- Modernized constructs.
- C23 features introduced.
- Removed compatibility code.
- Preserved macros and reasons.
- Compiler requirements.
- Test results.
- Remaining opportunities.
