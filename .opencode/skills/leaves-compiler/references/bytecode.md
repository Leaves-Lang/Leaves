# Leaves Bytecode Reference

## Identity

Source extension:

    .leaf

Compiled extension:

    .leafc

The bytecode identity is independent from Lua.

A proposed signature is:

    1B 4C 56 53

Equivalent C representation:

    #define LV_SIGNATURE "\x1b" "LVS"

Verify the accepted bytecode design decision before
implementing a signature change.

## Separate Version Domains

Maintain separate concepts:

- Leaves product version.
- Public C API version.
- Native ABI version.
- Bytecode format version.

Do not automatically change all version domains
for every product release.

## Initial Format Policy

The initial implementation may retain Lua 5.5.1's
underlying instruction architecture and serialization
approach while using independent Leaves identification.

Do not introduce an unapproved binary layout redesign.

## Shared Definitions

Keep these components synchronized:

- Opcode definitions.
- Operand field definitions.
- Code generator.
- VM decoder.
- Serializer.
- Loader.
- Bytecode compiler.
- Disassembler.

Avoid duplicated instruction metadata.

## Format Changes

A representation change requires documentation of:

- Previous representation.
- New representation.
- Compatibility impact.
- Loader behavior.
- Required version changes.
- Migration requirements.
- Verification strategy.

## Serialization Invariants

Review:

- File signature.
- Format version.
- Numeric representation requirements.
- Instruction representation.
- Function prototype structure.
- Constants.
- Nested functions.
- Upvalue metadata.
- Debug metadata.
- String representation.

Do not assume the existing native binary representation
is portable across all architectures.

## Input Handling

Reject incompatible or unsupported chunks clearly.

Validate declared sizes and available input before
using serialized data.

Preserve controlled failure behavior for truncated
or unsupported files.

Do not advertise bytecode loading as a security
sandbox for untrusted input.

## Round-trip Testing

Test:

    Source -> Compile -> Execute

    Source -> Compile -> Serialize
           -> Load -> Execute

    Source -> Compile -> Strip debug information
           -> Load -> Execute

Verify:

- Equivalent execution.
- Function nesting.
- Constants.
- Upvalues.
- Multiple results.
- Debug metadata when retained.
- Correct rejection of incompatible versions.

## Compatibility Policy

Lua binary chunks do not need to remain loadable
by Leaves.

Source language compatibility does not imply binary
chunk compatibility.
