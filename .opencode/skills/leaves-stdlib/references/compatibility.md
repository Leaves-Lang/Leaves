# Standard Library Compatibility

## Observable Contracts

For each library function record:

- Script-visible name.
- Accepted argument types.
- Optional arguments.
- Default values.
- Result count.
- Result types.
- Errors.
- Side effects.
- Metamethod behavior.

## Multiple Return Values

Test result count explicitly.

```lua
local function count(...)
  return select("#", ...)
end

assert(count(1, nil, 3) == 3)
```

Do not confuse a missing result with an explicit nil result.

## Binary Strings

```lua
local s = "ab\0cd"

assert(#s == 5)
assert(string.byte(s, 3) == 0)
assert(string.sub(s, 3, 4) == "\0c")
```

Avoid accidental truncation at embedded zero bytes.

## Error Behavior

Compare:

- Success versus failure.
- Error value type.
- Argument identification.
- Error message content where required.
- Return behavior.
- Side effects before failure.

Do not require byte-identical platform error messages
when operating system messages differ.

## Table Functions

```lua
local t = {1, 2, 3}

table.insert(t, 2, 10)

assert(t[1] == 1)
assert(t[2] == 10)
assert(t[3] == 2)

assert(table.remove(t, 2) == 10)
```

## Coroutine Functions

```lua
local co = coroutine.create(function()
  coroutine.yield(10)
  return 20
end)

local ok, value = coroutine.resume(co)

assert(ok and value == 10)

ok, value = coroutine.resume(co)

assert(ok and value == 20)
```

## Numeric Results

Check both value and numeric representation when relevant.

```lua
assert(math.type(math.floor(1.5)) == "integer")
```

## Compatibility Exceptions

Expected Leaves differences may include:

- Product version text.
- Interpreter name.
- Default script paths.
- Module filename extensions.
- Environment variable names.
- Bytecode identity.
- Native module symbols.

Do not treat unrelated behavior differences as
acceptable branding changes.
