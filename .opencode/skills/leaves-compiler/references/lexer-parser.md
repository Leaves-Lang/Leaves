# Lexer and Parser Reference

## Source Pipeline

    Source input
        |
        v
    Input stream
        |
        v
    Lexer
        |
        v
    Parser
        |
        v
    Code generation

Verify actual state structures and function boundaries.

## Lexer Responsibilities

- Read source characters.
- Recognize identifiers.
- Recognize reserved words.
- Recognize numeric literals.
- Recognize string literals.
- Recognize operators.
- Skip comments.
- Maintain source line information.
- Produce lexical diagnostics.

## Character Classification

Do not assume that a plain char can represent every
possible byte value as a nonnegative integer.

Distinguish:

- End-of-input values.
- Unsigned byte values.
- Source character classification.
- Script string data.

Avoid introducing unintended locale dependence.

## String Cases

Test:

```lua
local a = "hello"
local b = 'world'
local c = [[multiple
lines]]
local d = [=[nested [[content]]]=]
local e = "abc\0def"
local f = "\x41"
local g = "\u{4E2D}"
```

Verify escape semantics against the matching Lua manual
and actual reference behavior.

## Numeric Cases

Test decimal and hexadecimal forms supported by
the reference implementation.

Examples:

```lua
local a = 123
local b = 3.14159
local c = 1e10
local d = 0xff
local e = 0x1.8p1
```

Review:

- Integer range.
- Floating-point conversion.
- Decimal separators.
- Exponent recognition.
- Adjacent operators.
- Invalid literal diagnostics.

## Expression Parsing

Preserve operator precedence and associativity.

Examples:

```lua
local a = 2 + 3 * 4
local b = 2 ^ 3 ^ 2
local c = -2 ^ 2
local d = false or true and false
local e = "a" .. "b" .. "c"
```

Do not infer precedence from C language operators.

## Scope Management

Test:

```lua
local x = 10

do
  local x = x + 1
  assert(x == 11)
end

assert(x == 10)
```

Verify activation order and visibility of new locals.

## Closure Resolution

```lua
local function counter()
  local n = 0

  return function()
    n = n + 1
    return n
  end
end

local nextvalue = counter()

assert(nextvalue() == 1)
assert(nextvalue() == 2)
```

Review lexical binding and upvalue lifetime.

## Version-specific Syntax

Inventory all syntax supported by Lua 5.5.1.

Do not use Lua 5.4 grammar as a complete grammar
reference for Leaves.

Add fixtures for version-specific constructs discovered
during the source audit.

## Diagnostic Categories

- Invalid symbols.
- Invalid numerals.
- Invalid escape sequences.
- Unfinished strings.
- Unfinished comments.
- Missing delimiters.
- Invalid assignments.
- Invalid control-flow jumps.
- Excessive nesting.
- Register or local variable limits.

Preserve original rejection behavior unless a deliberate
Leaves design decision specifies otherwise.
