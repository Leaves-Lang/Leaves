# Runtime Object Lifetime

## Ownership Categories

Classify each relevant value as:

- Runtime-owned object.
- Garbage-collected object.
- Stack-rooted value.
- Borrowed pointer.
- Temporary buffer.
- External resource.
- Static storage.
- Application-owned memory.

A pointer type alone does not establish ownership.

## Allocation Boundaries

Operations that allocate memory may also trigger:

- Garbage collection.
- Object movement within independently resized storage.
- Stack growth.
- Allocation failure.
- Runtime error propagation.

Inspect the actual implementation.

Do not assume every allocation moves GC objects.

Distinguish GC object lifetime from stack relocation.

## Stack Relocation

When stack storage changes:

- Existing stack addresses may become invalid.
- Cached register pointers may become invalid.
- Open upvalue references may require restoration.
- Call frame stack references may require restoration.

Prefer existing stack-relative mechanisms.

Never perform pointer subtraction on unrelated arrays.

Save valid offsets before storage relocation.

## Closures and Upvalues

Inspect:

- Open upvalues.
- Closed upvalues.
- Closure references.
- Stack-backed values.
- Captured local variables.
- Upvalue closure order.

Do not assume an upvalue always points into the stack.

## Temporary Values

Before an operation that can trigger collection:

1. Identify temporary collectable objects.
2. Determine whether each is rooted.
3. Establish reachability when required.
4. Perform the operation.
5. Restore invalidated stack references.
6. Release temporary roots when safe.

Use established runtime mechanisms.

## External Resources

Examples:

- Files.
- Native library handles.
- Operating system buffers.
- Platform resources.

Consider runtime errors and non-local control transfer.

Ordinary return-based cleanup may be insufficient.

## Object Representation Review

When changing a runtime type record:

- sizeof.
- alignof.
- Field order.
- Tag representation.
- Pointer fields.
- Allocation size.
- Collector traversal.
- Destruction behavior.
- Initialization behavior.
- Supported platform differences.

Do not use packed runtime structures without an
explicitly approved and measured design.

## Lifetime Review Questions

For each changed pointer:

- Who owns the object?
- What keeps it alive?
- Can allocation occur?
- Can collection occur?
- Can the stack relocate?
- Can an error bypass cleanup?
- Can execution yield?
- Can the pointer outlive its owner?
- Is the reference still valid after the operation?
