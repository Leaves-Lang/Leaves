# Leaves Numeric Semantics

## Primary Rule

Leaves preserves Lua 5.5.1 script numeric semantics.

C23 is the implementation language, not the definition
of the scripting language's arithmetic behavior.

## Runtime Types

Use the configured runtime types:

- lv_Integer.
- lv_Unsigned.
- lv_Number.

Do not replace these with arbitrary fixed-width types
without a separate numeric representation decision.

## Integer Arithmetic

Preserve intentional modular integer arithmetic.

C signed integer overflow remains undefined behavior.

C23 two's complement representation does not make
ordinary signed overflow defined.

Use established runtime arithmetic helpers.

Do not replace intentional wrapping arithmetic with
ckd_add, ckd_sub, or ckd_mul.

Checked arithmetic is appropriate for internal
allocation and capacity calculations, not automatically
for script arithmetic.

## Division and Modulo

Lua floor division is not always equivalent to
C signed integer division.

Lua modulo is not always equivalent to the C
remainder operator.

Test:

```lua
assert(-7 // 3 == -3)
assert(7 // -3 == -3)
assert(-7 % 3 == 2)
assert(7 % -3 == -2)
```

Inspect configured numeric behavior for exceptional cases.

## Bitwise Operations

Verify:

- Negative shift counts.
- Large shift counts.
- Integer conversion.
- Logical shifts.
- Bit width.
- Shift-by-zero behavior.

Do not emit a C shift with an invalid shift count.

## Floating-Point Operations

Preserve relevant behavior involving:

- Rounding.
- NaN.
- Positive infinity.
- Negative infinity.
- Negative zero.
- Integer conversion.
- Mixed numeric comparisons.

Do not enable fast-math transformations.

## Integer and Float Comparisons

Large integers may not be exactly representable
in the configured floating-point type.

Do not replace mixed numeric comparison helpers with
unconditional casts to floating point.

## Conversion

Review:

- Numeric string conversion.
- Float-to-integer conversion.
- Integer-to-float conversion.
- Out-of-range conversion.
- Exact versus inexact conversion.
- Integer representation limits.

## Script Test Examples

```lua
assert(math.type(1) == "integer")
assert(math.type(1.0) == "float")

assert(1 == 1.0)
assert(3 / 2 == 1.5)
assert(3 // 2 == 1)
```

When the configured integer implementation supports
the corresponding limits:

```lua
assert(math.maxinteger + 1 == math.mininteger)
assert(math.mininteger - 1 == math.maxinteger)
```

Record any platform-specific numeric configuration
differences.

## Optimization Policy

Do not:

- Reassociate floating-point expressions without approval.
- Remove observable exceptional behavior.
- Introduce fast-math.
- Assume multiplication and division transformations
  preserve all floating-point values.
- Replace language arithmetic with native C operations
  without proving equivalence.
