# C23 Modernization Patterns

These examples are illustrative.

They are not verified replacements for specific Lua
5.5.1 definitions.

## Pattern 1 — Boolean Predicates

Before:

```c
static int ispositive (lv_Integer n) {
  return n > 0;
}
```

After:

```c
static bool ispositive (lv_Integer n) {
  return n > 0;
}
```

Only apply when all callers require boolean semantics.

## Pattern 2 — Pointer Initialization

Before:

```c
Table *t = NULL;
```

After:

```c
Table *t = nullptr;
```

Check generic and variadic use separately.

## Pattern 3 — Compile-Time Constants

Before:

```c
#define INITIAL_CAPACITY 32u
```

After:

```c
constexpr unsigned INITIAL_CAPACITY = 32u;
```

Only when preprocessing and type requirements permit.

## Pattern 4 — Compile-Time Validation

```c
#include <limits.h>

static_assert(sizeof(Instruction) * CHAR_BIT >= 32,
              "instruction representation is too small");
```

Use only if the instruction implementation genuinely
requires at least 32 bits.

## Pattern 5 — Type-Safe Inline Functions

Before:

```c
#define iszero(x) ((x) == 0)
```

After:

```c
static inline bool iszero (lv_Integer x) {
  return x == 0;
}
```

Only valid if the relevant inputs are lv_Integer values
and the conversion preserves semantics.

## Pattern 6 — Preserve Lazy Evaluation

Do not mechanically replace:

```c
#define validobject(p) ((p) != NULL && checkobject(p))
```

with a function that evaluates checkobject before
checking the pointer.

Always preserve short-circuit behavior and inspect
multiple evaluations of macro arguments.

## Pattern 7 — Checked Multiplication

When <stdckdint.h> is supported:

```c
#include <stddef.h>
#include <stdckdint.h>

[[nodiscard]]
static bool checksize (size_t n, size_t size, size_t *result) {
  size_t total;
  if (ckd_mul(&total, n, size))
    return false;
  *result = total;
  return true;
}
```

The output remains unchanged when overflow occurs.

Integrate with existing runtime allocation failure
handling rather than introducing an unrelated contract.

## Pattern 8 — Portable Checked Multiplication

When checked arithmetic facilities are unavailable:

```c
#include <stdint.h>
#include <stddef.h>

[[nodiscard]]
static bool checksize (size_t n, size_t size, size_t *result) {
  if (size != 0 && n > SIZE_MAX / size)
    return false;
  *result = n * size;
  return true;
}
```

Do not duplicate fallback implementations throughout
the project.

## Pattern 9 — Empty Initialization

Before:

```c
Config cfg = {0};
```

After:

```c
Config cfg = {};
```

Use when equivalent and supported.

Do not assume semantic initialization always produces
an identical byte representation to memset.

## Pattern 10 — Intentional Fallthrough

```c
switch (kind) {
  case KIND_FIRST:
    prepare();
    [[fallthrough]];
  case KIND_SECOND:
    execute();
    break;
}
```

## Pattern 11 — Non-returning Functions

```c
[[noreturn]]
static void fatalerror (const char *message);
```

Only apply when the function cannot return normally.

## Pattern 12 — Digit Separators

```c
constexpr int MAX_STACK = 1'000'000;
```

Preserve the original numeric value and appropriate type.

## Pattern 13 — Binary Literals

```c
constexpr unsigned FLAG_ACTIVE = 0b0000'0001u;
constexpr unsigned FLAG_MARKED = 0b0000'0010u;
```

Prefer hexadecimal when it is more natural for
existing instruction or memory representation.

## Pattern 14 — Preserve Lvalue Macros

A macro such as:

```c
#define fieldof(o) ((o)->field)
```

may be used as:

```c
fieldof(obj) = value;
```

A value-returning inline function is not an equivalent
replacement.

Keep the macro or redesign all call sites deliberately.

## Pattern 15 — Avoid Accidental Signed Overflow

Do not replace an existing unsigned arithmetic helper
with a signed expression merely because C23 requires
two's complement signed integer representation.

Representation and overflow semantics are distinct.
