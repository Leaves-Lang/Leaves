---
name: leaves-performance
description: Measure, profile, and optimize Leaves interpreter and compiler performance using reproducible benchmarks, allocation measurements, machine code inspection, C23 implementation improvements, LTO, and PGO while preserving scripting correctness.
---

# Leaves Performance Engineering

## Objective

Preserve or improve performance relative to the
original Lua 5.5.1 implementation.

Prioritize small, measurable, maintainable improvements.

Correctness is mandatory.

## References

Read:

- references/benchmarking.md
- references/optimization-policy.md

Use related skills:

- leaves-vm
- leaves-memory
- leaves-compiler
- leaves-testing
- leaves-cmake
- leaves-review

## Performance Philosophy

- Measure before optimizing.
- Establish a reproducible baseline.
- Identify actual bottlenecks.
- Change one coherent factor at a time.
- Validate execution results.
- Measure the candidate.
- Assess measurement variability.
- Explain trade-offs.

Do not claim an optimization is successful
without measurements.

## Baseline

Record:

- Source revision.
- Reference implementation.
- Operating system.
- CPU architecture.
- CPU model when available.
- Compiler version.
- Compiler frontend.
- Optimization flags.
- Build configuration.
- Runtime numeric configuration.
- Benchmark inputs.

Compare equivalent builds whenever possible.

## Workload Categories

Measure representative workloads involving:

- Interpreter startup.
- Source compilation.
- Integer arithmetic.
- Floating-point arithmetic.
- Numeric loops.
- Generic iteration.
- Function calls.
- Tail calls.
- Closures.
- Tables.
- Strings.
- Metamethods.
- Coroutines.
- Garbage collection.
- Allocation pressure.
- Bytecode loading.

Use a mixture of focused microbenchmarks and
realistic combined workloads.

## Correctness Before Timing

Every benchmark must have a known valid result
or another verification mechanism.

Confirm that reference and candidate perform
equivalent work.

Do not compare workloads that terminate early
or produce different results.

## Measurement

Use appropriate tools available on the current platform.

Possible metrics:

- Wall-clock time.
- CPU time.
- Peak memory.
- Allocation count.
- Allocated bytes.
- Garbage collection activity.
- Instructions retired.
- CPU cycles.
- Branch behavior.
- Cache behavior.
- Executable size.
- Generated function size.

Do not invent unavailable metrics.

## Hot Path Investigation

Inspect:

- Instruction dispatch.
- Value access.
- Type checks.
- Table lookup.
- Short string handling.
- Arithmetic operations.
- Function calls.
- Stack access.
- Memory allocation.
- Garbage collection barriers.

Use profiling evidence to prioritize investigations.

## Source Optimization Candidates

Consider:

- Removing proven redundant computations.
- Eliminating repeated independent loads.
- Improving local variable lifetimes.
- Reducing unnecessary conversions.
- Improving typed inline accessors.
- Reducing redundant instruction decoding.
- Avoiding unnecessary temporary allocations.
- Improving data locality.
- Separating cold error paths when measured.

Do not assume a shorter source implementation is faster.

## Compiler Optimization

Evaluate:

- Normal Release optimization.
- Alternative optimization levels.
- Link-time optimization.
- Profile-guided optimization.

Keep optimization options configurable.

Compare each configuration against an appropriate
baseline.

Do not enable native CPU tuning by default for
portable release artifacts.

## Prohibited Optimizations

Do not:

- Enable fast-math.
- Change integer overflow semantics.
- Remove required write barriers.
- Remove necessary type checks.
- Remove required runtime errors.
- Disable observable debug behavior.
- Assume invalid aliasing contracts.
- Introduce unchecked allocation size arithmetic.
- Use undefined behavior as an optimization.
- Alter benchmark inputs to improve results.

## Regression Investigation

Treat a reproducible regression above approximately
2 percent as a default investigation trigger,
not an automatic failure threshold.

Account for:

- Measurement noise.
- Workload variation.
- CPU frequency.
- Thermal conditions.
- Background activity.
- Build differences.
- Code size trade-offs.

Do not report statistically insignificant differences
as proven improvements.

## Optimization Scope

Initial Leaves development favors small improvements.

Do not introduce without separate approval:

- JIT compilation.
- A new VM architecture.
- A new garbage collection algorithm.
- A completely new object representation.
- NaN boxing.
- Mandatory SIMD instruction sets.
- A custom global memory allocator.

## Completion Report

Provide:

1. Optimization hypothesis.
2. Identified bottleneck.
3. Baseline environment.
4. Source changes.
5. Correctness verification.
6. Measurement method.
7. Before and after results.
8. Variability.
9. Trade-offs.
10. Recommendation to keep, revise, or revert.
