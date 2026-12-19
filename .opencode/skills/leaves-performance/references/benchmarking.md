# Benchmarking Reference

## Benchmark Layout

    benchmarks/
      startup/
      compiler/
      arithmetic/
      loops/
      calls/
      closures/
      tables/
      strings/
      metamethods/
      coroutines/
      memory/
      gc/
      workloads/

## Measurement Principles

- Use equivalent compiler configurations.
- Validate benchmark outputs.
- Warm up relevant workloads.
- Repeat measurements.
- Alternate reference and candidate execution.
- Record individual runs.
- Report median and variability.
- Investigate unexpected outliers.

Do not include unrelated build time in execution
measurements.

## Integer Loop

```lua
local n = 1000000
local sum = 0

for i = 1, n do
  sum = sum + i
end

assert(sum == 500000500000)

print(sum)
```

This fixture assumes a compatible integer configuration.

Adapt bounded inputs for narrower numeric configurations.

## Function Calls

```lua
local function add(a, b)
  return a + b
end

local result = 0

for i = 1, 1000000 do
  result = add(result, 1)
end

assert(result == 1000000)

print(result)
```

## Table Access

```lua
local t = {}

for i = 1, 100000 do
  t[i] = i
end

local sum = 0

for i = 1, 100000 do
  sum = sum + t[i]
end

assert(sum == 5000050000)

print(sum)
```

## Allocation Pressure

```lua
local total = 0

for i = 1, 100000 do
  local t = {i, i + 1, i + 2}
  total = total + t[1]
end

assert(total == 5000050000)

print(total)
```

## Closure Workload

```lua
local function counter()
  local n = 0

  return function()
    n = n + 1
    return n
  end
end

local c = counter()
local value

for i = 1, 1000000 do
  value = c()
end

assert(value == 1000000)

print(value)
```

## Measurement Duration

Choose workload sizes that avoid measurements
dominated by process startup or timer resolution.

Measure startup separately.

Do not increase workload sizes until they cause
uncontrolled resource usage.

## Windows Tools

Possible tools:

- PowerShell.
- hyperfine when installed.
- Windows Performance Recorder.
- Windows Performance Analyzer.
- Visual Studio performance tools.
- LLVM object inspection tools.

PowerShell Measure-Command can support initial
investigation but is not sufficient evidence for
small performance differences by itself.

## Linux Tools

Possible tools:

- hyperfine.
- perf.
- time.
- llvm-objdump.

## macOS Tools

Possible tools:

- Instruments.
- time.
- hyperfine.
- LLVM inspection tools.

## Report Format

| Benchmark | Reference | Candidate | Change | Variability |
|---|---|---|---|---|

Record the unit and measurement method.

Runtime change:

    (candidate_time - reference_time)
    / reference_time * 100

A negative runtime change indicates less elapsed time.

Speedup:

    reference_time / candidate_time

Do not confuse runtime reduction with percentage speedup.
