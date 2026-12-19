# Garbage Collector Reference

## Purpose

This is a conceptual checklist.

The original Lua 5.5.1 collector implementation is
the authoritative implementation reference.

Inspect its actual collector states, color representation,
age fields, barriers, and traversal functions.

## Collector Modes

Preserve the supported behavior of:

- Incremental garbage collection.
- Generational garbage collection.

Do not assume both collector modes use identical
barrier or traversal rules.

## Reachability

Inspect references originating from:

- Main runtime state.
- Active threads.
- Runtime stacks.
- Registry.
- Closures.
- Upvalues.
- Function prototypes.
- Tables.
- Metatables.
- Userdata values.
- Compiler temporary roots.
- Pending finalizers.

A pointer held only in a C local variable is not
automatically a collector root.

## Tri-Color Model

Conceptually distinguish:

- White objects.
- Gray objects.
- Black objects.

Inspect the actual implementation before assuming
specific bit values or collector phases.

Collector correctness depends on preserving the
relevant marking invariants.

## Write Barriers

Review every mutation that introduces a reference
from one collectable object to another.

Examples:

- Table key insertion.
- Table value assignment.
- Closure initialization.
- Upvalue assignment.
- Prototype references.
- Metatable assignment.
- Userdata value assignment.

Inspect existing forward and backward barrier mechanisms.

Do not add or remove barriers mechanically.

A barrier must be appropriate to the collector mode,
object state, and mutation.

## Generational Collection

Inspect:

- Object ages.
- Young object traversal.
- Old-to-young references.
- Promotion rules.
- Remembered references.
- Age transitions.
- Minor and major collections.

Do not infer age relationships solely from color flags.

## Weak Tables

Preserve distinctions between:

- Weak keys.
- Weak values.
- Weak keys and values.
- Ephemeron behavior.
- Strong references.

Weak reference handling may require repeated traversal
before reachability stabilizes.

Do not simplify ephemeron processing without a complete
correctness argument.

## Finalization

Preserve:

- Finalizer registration.
- Finalizer scheduling.
- Finalizer error handling.
- Object resurrection behavior.
- Runtime shutdown behavior.
- Finalization during collection.

Do not assume an object becomes permanently unreachable
immediately after a finalizer runs.

## Emergency Collection

Inspect the implementation's behavior during allocation
failure and emergency collection.

Do not introduce recursive allocation dependencies
into critical collector paths.

## Collector Optimization Candidates

Possible future investigations:

- Traversal frequency.
- Allocation accounting overhead.
- Temporary object pressure.
- Collector stepping policy.
- Write barrier overhead.
- Object locality.

Require correctness verification before performance
evaluation.

## Collector Test Categories

- Reachable object retention.
- Unreachable object reclamation.
- Weak table semantics.
- Cyclic references.
- Closures with retained upvalues.
- Coroutine lifetime.
- Finalizer execution.
- Finalizer resurrection.
- Repeated collection.
- Allocation during collection.
- Collector mode changes.

Do not require identical collection timing unless it
is an explicit observable contract.
