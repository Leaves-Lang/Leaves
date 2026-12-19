---
name: leaves-memory
description: Analyze, implement, and refactor Leaves memory management, runtime allocation, garbage collection, object lifetime, stack relocation, memory accounting, write barriers, and C23 memory-related correctness while preserving Lua 5.5.1 runtime invariants.
---

# Leaves Memory Management

## Objective

Maintain reliable, efficient, and understandable memory
management in Leaves.

Preserve the core allocation and garbage collection
behavior inherited from Lua 5.5.1 unless an explicit
design decision authorizes a change.

## References

Read applicable references:

- references/allocator.md
- references/garbage-collector.md
- references/object-lifetime.md

Use related skills when appropriate:

- leaves-c23
- leaves-vm
- leaves-testing
- leaves-performance
- leaves-review

## Relevant Subsystems

Inspect the actual implementations corresponding to:

- Runtime allocator.
- Garbage collector.
- Runtime state.
- Tagged values.
- Strings.
- Tables.
- Function prototypes.
- Closures.
- Upvalues.
- Coroutines.
- Execution stack.
- Userdata.

Inspect the original Lua 5.5.1 implementation when
validating inherited behavior.

## Mandatory Invariants

Preserve:

- Allocator contracts.
- Object ownership.
- Object reachability.
- GC object initialization.
- Object size calculations.
- Memory accounting.
- Stack relocation correctness.
- Garbage collection barriers.
- Finalizer behavior.
- Allocation failure handling.
- Emergency collection behavior.
- Open upvalue consistency.
- Runtime error propagation.

Do not assume an object remains reachable merely
because a local C pointer references it.

## Allocation Policy

Use the Leaves runtime allocator for runtime-owned memory.

Do not introduce direct calls to:

- malloc
- calloc
- realloc
- free

inside runtime subsystems that should use the
configured runtime allocator.

Exceptions may include:

- The default allocator implementation.
- Independent command-line tool allocations.
- Explicitly approved platform integration.

Inspect existing ownership rules before making changes.

## Allocation Failure

Every allocation-sensitive change must account for:

- Allocation failure.
- Reallocation failure.
- Allocation retries.
- Emergency garbage collection.
- Runtime error propagation.
- Partial initialization.
- Cleanup of acquired resources.

Never overwrite the only reference to an existing allocation
before confirming successful reallocation.

Preserve the runtime's existing error-handling contract.

## Size Calculations

Review:

- Element count multiplication.
- Header plus payload calculations.
- Capacity growth.
- Array lengths.
- Alignment padding.
- Type conversions.
- Maximum representable object sizes.

Use C23 checked arithmetic where appropriate and supported.

Do not change intentional language-level modular arithmetic.

Avoid duplicated checked arithmetic implementations.

## Garbage Collection

Before modifying collector-sensitive code:

1. Identify object types involved.
2. Identify current ownership and reachability.
3. Identify the active collector states.
4. Identify write barrier requirements.
5. Identify possible allocation boundaries.
6. Inspect collector traversal and marking code.
7. Inspect finalization requirements.
8. Identify generational collection implications.

Do not remove a write barrier because it appears redundant.

A barrier may be removed only when its redundancy is
demonstrated for every relevant collector state.

## Stack Relocation

Treat stack pointers as potentially invalidated across
operations that can relocate the stack.

Inspect:

- Saved stack addresses.
- Stack indices.
- Stack-relative offsets.
- Open upvalue references.
- Call frame references.
- Cached register addresses.

Use existing runtime save and restore mechanisms.

Do not introduce alternative stack relocation mechanisms
without an approved design.

## Object Initialization

A partially initialized object must never be exposed
to object traversal in an invalid state.

Verify:

- Initialization order.
- GC registration order.
- Tag initialization.
- Pointer field initialization.
- Rooting.
- Cleanup after failure.

Preserve valid collector-visible states.

## Object Representation

Do not change the representation of:

- TValue.
- Value.
- GCObject.
- TString.
- Table.
- Closure.
- Proto.
- UpVal.
- CallInfo.
- Runtime state.

without documenting:

- Original layout.
- Proposed layout.
- Alignment.
- Size.
- Ownership.
- Traversal requirements.
- Affected operations.
- Performance implications.

## Non-Local Control Flow

Account for:

- Protected calls.
- Runtime errors.
- setjmp and longjmp.
- Coroutine suspension.
- Coroutine resumption.

Do not assume that ordinary function return paths
will always execute.

Do not rely on C automatic cleanup mechanisms that
are bypassed by non-local control transfers.

## Modernization Rules

Consider:

- static_assert for actual layout requirements.
- alignof for alignment validation.
- Checked allocation size calculations.
- Type-safe internal helpers.
- Explicit ownership documentation.
- Reduced unnecessary allocation.

Avoid:

- Unproven restrict qualifiers.
- Speculative object packing.
- Unverified aliasing assumptions.
- Unnecessary per-object metadata.
- Replacing the collector architecture prematurely.

## Verification

Where applicable run:

- Normal allocation tests.
- Allocation failure tests.
- Garbage collection stress tests.
- Weak table tests.
- Finalizer tests.
- Coroutine collection tests.
- Stack growth tests.
- Custom allocator tests.
- AddressSanitizer.
- UndefinedBehaviorSanitizer.

A sanitizer build does not replace semantic testing.

## Completion Report

Report in Chinese:

1. Affected memory subsystem.
2. Original ownership and lifetime rules.
3. Changes made.
4. Preserved collector invariants.
5. Allocation failure implications.
6. Memory layout changes.
7. Verified tests.
8. Remaining risks.
