# Leaves Allocator Reference

## Runtime Allocation Model

Leaves inherits a configurable runtime allocator model
from Lua.

Inspect the actual public allocator declaration and
internal allocation wrappers before modifying them.

The intended public type follows the Leaves namespace:

```c
typedef void *(*lv_Alloc) (void *ud, void *ptr,
                           size_t osize, size_t nsize);
```

Verify this declaration against the actual implementation.

## Allocation Operations

Distinguish:

- New allocation.
- Reallocation.
- Deallocation.
- Allocation failure.

Do not assume osize always represents the previous
physical allocation size when ptr is null.

Inspect the exact inherited allocator contract.

## Ownership

Runtime-owned allocations must follow runtime accounting.

Examples include:

- Runtime objects.
- String storage.
- Table storage.
- Function prototypes.
- Instruction arrays.
- Stack storage.
- Temporary compiler buffers.

## Size Types

Prefer size_t for allocation sizes.

Do not silently convert negative signed values into size_t.

Validate conversions before performing allocation
size arithmetic.

## Checked Arithmetic

When available:

```c
#include <stdckdint.h>

static bool getarraysize (size_t n, size_t size,
                          size_t *result) {
  size_t total;
  if (ckd_mul(&total, n, size))
    return false;
  *result = total;
  return true;
}
```

Header plus payload:

```c
static bool getobjectsize (size_t header, size_t payload,
                           size_t *result) {
  size_t total;
  if (ckd_add(&total, header, payload))
    return false;
  *result = total;
  return true;
}
```

These helpers illustrate arithmetic checks only.

Integrate them with the existing runtime error contract.

## Reallocation

Review:

- Existing pointer lifetime.
- References into the allocation.
- Reallocation success.
- Reallocation failure.
- Memory accounting.
- Required pointer restoration.

A successful reallocation may invalidate the old pointer
and all pointers derived from it.

Do not rely on the allocation remaining at the same address.

## Memory Accounting

Identify the implementation's actual counters and
accounting units.

Verify:

- Allocation increases.
- Reallocation growth.
- Reallocation shrinkage.
- Deallocation.
- Failed allocation.
- Collector debt adjustments.
- Memory reporting interfaces.

Do not assume all runtime accounting variables directly
represent allocated bytes.

## Array Growth

When changing growth policies evaluate:

- Maximum element count.
- Existing capacity.
- Minimum requested capacity.
- Growth arithmetic.
- Maximum allocation size.
- Allocation frequency.
- Temporary memory overhead.

Do not change growth factors without measurements.

## Allocation Tests

Recommended tests:

- Empty allocation cases according to allocator contract.
- Small allocations.
- Repeated growth and shrinkage.
- Large valid allocations.
- Capacity-limit handling.
- Controlled allocation failure.
- Custom allocator integration.
- Runtime shutdown accounting.

Use bounded local tests.

Do not depend on exhausting the entire host system memory.
