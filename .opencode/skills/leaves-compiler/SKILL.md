---
name: leaves-compiler
description: Analyze and implement the Leaves compiler, including source input, lexical analysis, parsing, expression handling, scope management, register allocation, code generation, instruction encoding, constant folding, debug metadata, and bytecode serialization.
---

# Leaves Compiler Development

## Objective

Maintain a compact and efficient compiler derived
from Lua 5.5.1.

Preserve the complete Lua 5.5.1 scripting syntax
and language semantics.

Modernize implementation details without redesigning
the language.

## References

Read applicable references:

- references/lexer-parser.md
- references/code-generation.md
- references/bytecode.md

Use related skills:

- leaves-c23
- leaves-memory
- leaves-vm
- leaves-testing
- leaves-review

## Compiler Pipeline

Identify the actual implementation of:

- Source input.
- Tokenization.
- Lexical state.
- Recursive descent parsing.
- Expression descriptors.
- Function compilation state.
- Scope management.
- Register allocation.
- Instruction generation.
- Jump patching.
- Constant management.
- Function prototypes.
- Debug information.
- Bytecode serialization.

Verify all details against Lua 5.5.1.

## Language Compatibility

Preserve:

- Keywords.
- Token recognition.
- Comments.
- String escape rules.
- Numeric literal rules.
- Long string handling.
- Operator precedence.
- Operator associativity.
- Expression evaluation semantics.
- Local variable scope.
- Function declarations.
- Multiple assignments.
- Multiple return values.
- Varargs.
- Loops.
- Closures.
- Upvalues.
- Labels and jumps.
- Local variable attributes.
- All version-specific Lua 5.5.1 language features.

Do not introduce new language syntax.

Do not remove supported syntax.

## Parser Architecture

Preserve the compact parser and code generation model
unless a separate design has been approved.

Do not introduce:

- A mandatory intermediate AST.
- An external parser generator.
- A mandatory intermediate representation.
- An LLVM backend.
- A new optimizer framework.

These are not required for the initial Leaves compiler.

## Lexer Rules

Preserve exact token boundaries.

Review:

- End-of-input handling.
- Character classification.
- Escape sequence processing.
- Numeric literal boundaries.
- Comment delimiters.
- Line counting.
- Source position information.
- Buffer allocation.
- Diagnostic generation.

Do not introduce locale-dependent behavior inadvertently.

## Scope and Closures

Preserve:

- Local variable activation.
- Scope exit behavior.
- Captured variables.
- Upvalue resolution.
- Variable visibility.
- To-be-closed variable behavior.
- Jump legality.

Inspect interactions between parser state and
runtime closure representation.

## Register Allocation

Before changing register management inspect:

- Active local variables.
- Temporary registers.
- Expression locations.
- Function arguments.
- Multiple return handling.
- Maximum register limits.
- Register release order.
- Pending jumps.

Never introduce register reuse based solely on
visual source-level variable lifetime.

## Code Generation

Preserve:

- Instruction semantics.
- Operand encoding.
- Jump destinations.
- Evaluation dependencies.
- Metamethod fallback behavior.
- Error behavior.
- Debug line information.
- Function prototype structure.

Do not reorder observable operations unless equivalence
has been established.

## Constant Folding

Only fold expressions when:

- The result follows Leaves numeric semantics.
- No runtime side effects are removed.
- No metamethod behavior is bypassed.
- No required runtime error is suppressed.
- Floating-point behavior is preserved.
- Integer overflow semantics are preserved.

Do not assume C arithmetic exactly matches scripting
language arithmetic.

## Bytecode

Leaves has an independent bytecode identity.

Maintain consistency between:

- Compiler.
- Instruction definitions.
- VM execution.
- Serializer.
- Loader.
- Disassembler.

Do not change an instruction representation in only
one subsystem.

Bytecode layout changes require a documented
compatibility decision.

## Error Handling

Preserve meaningful syntax diagnostics.

Review:

- Source names.
- Line numbers.
- Unexpected token reporting.
- End-of-input diagnostics.
- Scope diagnostics.
- Function nesting limits.
- Register limits.

Do not silently accept malformed source that the
reference language rejects.

## Verification

Test:

- Valid source compilation.
- Invalid source diagnostics.
- Expression precedence.
- Nested scopes.
- Closures.
- Nested functions.
- Multiple assignment.
- Multiple returns.
- Varargs.
- Loops.
- Table constructors.
- Method calls.
- Metamethod-sensitive expressions.
- Bytecode round trips.
- Debug information.

Compare script-visible results with the reference
Lua 5.5.1 implementation.

## Completion Report

Report:

- Affected compiler stage.
- Preserved syntax and semantics.
- Modified data structures.
- Instruction generation changes.
- Diagnostic changes.
- Bytecode implications.
- Executed tests.
- Remaining risks.
