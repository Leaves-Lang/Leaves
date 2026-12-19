# Review Risk Classification

## Finding Severity

### P0 — Critical

Examples:

- Confirmed runtime memory corruption.
- Confirmed invalid object lifetime.
- Broken garbage collection invariants.
- Incorrect runtime object representation.
- Reproducible interpreter crash in supported usage.
- Incorrect execution of ordinary valid scripts
  with severe consequences.

Action:

- Block integration until resolved.

### P1 — High

Examples:

- Incorrect language semantics.
- Incorrect numeric behavior.
- Incorrect instruction execution.
- Broken coroutine behavior.
- Lost runtime errors.
- Missing required GC barrier.
- Broken supported platform build.
- Incorrect public API contract.
- Reproducible resource lifetime failure.

Action:

- Request changes before integration.

### P2 — Medium

Examples:

- Incorrect edge-case behavior.
- Recoverable platform incompatibility.
- Incomplete error reporting.
- Missing meaningful regression coverage.
- Reproducible performance regression.
- Unnecessary public API exposure.
- Significant maintainability issue.

Action:

- Address or explicitly document and accept the trade-off.

### P3 — Low

Examples:

- Minor naming inconsistency.
- Local readability improvement.
- Incomplete comment.
- Small documentation discrepancy.
- Non-critical cleanup.

Action:

- Address when appropriate.

### INFO — Informational

Examples:

- Optional modernization opportunity.
- Future design consideration.
- Additional benchmark suggestion.
- Clarification request.

Action:

- No mandatory immediate change.

## Confidence

Use independent confidence levels:

- CONFIRMED
- HIGH
- MEDIUM
- LOW
- NEEDS_INVESTIGATION

Do not present low-confidence speculation as a
confirmed defect.

## Implementation Risk

Low:

- Documentation.
- Local naming.
- Equivalent source formatting.
- Non-invasive compile-time checks.

Medium:

- Internal function extraction.
- Straightforward type modernization.
- Standard library helper changes.
- Build configuration changes.

High:

- Macro replacement in hot paths.
- Numeric conversion.
- Register allocation.
- Error propagation.
- Table resizing.
- String storage.
- Dynamic module lifetime.

Critical:

- Garbage collection barriers.
- Runtime object representation.
- Stack relocation.
- Upvalue lifetime.
- Instruction encoding.
- Collector state transitions.
- Coroutine execution state.
- Non-local runtime control flow.

Source file location alone does not determine severity.

A small change in a critical subsystem may still
have a low-risk implementation when equivalence is
demonstrated.

## Review Outcome

APPROVED:

No blocking findings and appropriate verification exists.

APPROVED_WITH_NOTES:

No blocking findings, with optional improvements
or documented limitations.

CHANGES_REQUESTED:

Concrete problems require correction.

BLOCKED:

A meaningful review cannot be completed because
required source, context, configuration, or verification
evidence is unavailable.

## Finding Template

    [P1] Short finding title

    Confidence:
    File:
    Function:
    Relevant source location:

    Problem:

    Triggering condition:

    Expected behavior:

    Current behavior:

    Consequence:

    Recommended correction:

    Verification:

## Review Discipline

Do not inflate finding severity based solely on
the theoretical importance of a subsystem.

Explain how the observed change creates a concrete
problem or why verification is insufficient.
