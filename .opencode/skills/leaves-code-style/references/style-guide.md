# Leaves C Source Style Guide

The original Lua 5.5.1 source is the primary stylistic
reference.

## 1. Indentation

Use two spaces.

```c
if (condition) {
  dofirst();
  dosecond();
}
```

Avoid:

```c
if (condition)
{
    dofirst();
    dosecond();
}
```

## 2. Function Definitions

```c
static int add (int a, int b) {
  return a + b;
}
```

```c
LV_API int lv_gettop (lv_State *L) {
  /* implementation */
}
```

## 3. Function Calls

```c
int result = add(a, b);
```

Avoid:

```c
int result = add (a, b);
```

## 4. Pointer Declarations

```c
lv_State *L;
TValue *o;
const char *s;
Table *t;
GCObject *obj;
```

Avoid:

```c
lv_State* L;
TValue* o;
```

## 5. Conditions

```c
if (n > 0)
  process(n);
```

```c
if (n > 0) {
  prepare(n);
  process(n);
}
else {
  finish();
}
```

## 6. Loops

```c
for (int i = 0; i < n; i++)
  process(i);
```

```c
while (n > 0) {
  process(n);
  n--;
}
```

## 7. Switch Statements

```c
switch (kind) {
  case KIND_EMPTY:
    return false;
  case KIND_VALUE:
    return true;
  default:
    return false;
}
```

## 8. Comments

Use Lua-style multiline comments.

```c
/*
** Check whether the requested size can be represented
** before attempting to allocate the array.
*/
```

Short comments may use:

```c
n++;  /* advance to the next entry */
```

Avoid comments that only repeat the code.

Bad:

```c
n++;  /* increment n */
```

## 9. Local Variables

Conventional short names are acceptable.

```c
lv_State *L;
global_State *g;
TValue *o;
TString *s;
Table *t;
CallInfo *ci;
const Instruction *pc;
```

Use meaningful names for less conventional concepts.

Do not artificially expand every short identifier.

## 10. Function Names

Preferred:

```c
lvV_execute()
lvH_get()
lvS_new()
lvC_step()
checksize()
getvalue()
```

Avoid changing the whole codebase to:

```c
lv_vm_execute_instruction_loop()
lv_table_get_element_by_key()
```

## 11. Assertions

Runtime assertions must describe runtime invariants.

```c
lv_assert(n >= 0);
```

Compile-time constraints should use C23 static_assert.

```c
static_assert(sizeof(lv_Integer) >= 4,
              "integer type is too small");
```

The chosen assertion must reflect a genuine requirement.

## 12. Include Organization

Preserve prefix and configuration ordering.

Example:

```c
#include "core/prefix.h"

#include <stddef.h>
#include <stdint.h>

#include "leaves/leaves.h"

#include "core/object.h"
#include "core/state.h"
#include "memory/gc.h"
```

Inspect required feature-test macros before reorganizing
system includes.

## 13. Preprocessor Directives

```c
#if defined(LV_USE_WINDOWS)
  /* Windows implementation */
#else
  /* Portable implementation */
#endif
```

Avoid unnecessary nesting.

## 14. Modern C23 Style

```c
static bool isempty (const Table *t) {
  return t == nullptr;
}
```

This is a formatting example, not a definition of
actual table emptiness semantics.

## 15. Formatting Scope

When editing an existing file:

- Match its local style.
- Avoid reordering unrelated functions.
- Avoid changing unrelated whitespace.
- Avoid renaming unrelated local variables.
- Avoid wrapping comments unnecessarily.
