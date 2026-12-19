# Leaves Optimization Policy

## Priority Order

1. Correctness.
2. Language compatibility.
3. Memory and lifetime correctness.
4. Portability.
5. Maintainability.
6. Measured performance.
7. Source aesthetics.

## Recommended Early Optimizations

- Eliminate verified redundant work.
- Improve compile-time invariant checking.
- Reduce unnecessary runtime conversions.
- Simplify equivalent hot-path expressions.
- Improve memory size calculations.
- Reduce temporary allocations.
- Evaluate compiler optimization options.
- Improve source-level inlining opportunities.

## Macro Versus Inline

A static inline function may improve:

- Type checking.
- Debugging.
- Maintainability.
- Argument evaluation consistency.

It does not guarantee better generated code.

Inspect optimized output for hot operations.

## Branch Hints

Do not add branch prediction hints based only
on intuition.

Require:

- A measured branch behavior.
- Representative workloads.
- Compiler support.
- A portable fallback.
- An observed benefit.

## Data Layout

Before changing structure layout measure:

- Object size.
- Alignment.
- Allocation frequency.
- Cache behavior.
- Padding.
- Total runtime memory footprint.

Review collector traversal and serialization assumptions.

A smaller structure does not always produce
a faster runtime.

## C23 Features

C23 is primarily a correctness and maintainability tool.

Do not assume:

- constexpr is faster than every macro.
- auto improves performance.
- nullptr changes generated code.
- Fixed enums reduce runtime cost.
- New bit utilities always outperform existing code.
- Unconditional inlining always helps.

## LTO

Evaluate:

- Build time.
- Link time.
- Binary size.
- Execution time.
- Cross-module inlining.
- Debugging impact.
- Toolchain compatibility.

Keep LTO configurable.

## PGO

Use representative training workloads.

Separate:

- Instrumented build.
- Training execution.
- Profile processing.
- Optimized rebuild.
- Independent evaluation.

Do not evaluate only on the same workloads used
to generate the profile.

Use toolchain-supported profile formats.

## Floating-Point Policy

Avoid:

- Fast-math transformations.
- Unapproved reassociation.
- Assumptions excluding NaN.
- Assumptions excluding infinity.
- Assumptions eliminating signed zero.

## Optimization Acceptance

Keep an optimization when:

- Correctness is verified.
- The result is reproducible.
- The benefit matches its maintenance cost.
- Relevant platforms remain supported.
- No unacceptable regression is introduced.

If evidence is inconclusive, retain the simpler
implementation or mark the experiment as inconclusive.

Do not label a failed optimization attempt as
a successful improvement.
