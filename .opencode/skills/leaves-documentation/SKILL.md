---
name: leaves-documentation
description: Create and maintain Simplified Chinese documentation for Leaves, including architecture documents, development specifications, migration records, task tracking, design decisions, verification reports, known issues, and persistent project context.
---

# Leaves Documentation

## Objective

Maintain accurate project documentation and persistent
development context across OpenCode sessions.

Documentation should serve both human developers
and future AI-assisted development tasks.

## References

Read as needed:

- references/documentation-templates.md

## Language Policy

Use Simplified Chinese for:

- Project documentation.
- Architecture explanations.
- Development guides.
- Migration records.
- Decision records.
- Progress reports.
- Test summaries.
- Known issue descriptions.

Use English for:

- Source code.
- Source code comments.
- Identifiers.
- Technical command names.
- API declarations.
- Compiler diagnostics quoted verbatim.

Preserve technical terminology when translation would
reduce precision.

## Documentation Principles

Documentation must be:

- Accurate.
- Concise.
- Traceable to actual implementation.
- Easy to update.
- Clear about verification status.
- Free from invented requirements.
- Free from fabricated measurements.

Do not document planned capabilities as implemented.

## Documentation Structure

Recommended directories:

    docs/
      architecture/
      development/
      decisions/
      migration/
      progress/
      language/
      api/

## Persistent Context

Maintain where applicable:

    docs/progress/STATUS.md
    docs/progress/TASKS.md
    docs/progress/MIGRATION.md
    docs/progress/KNOWN_ISSUES.md
    docs/progress/BENCHMARKS.md

Architectural decisions belong in:

    docs/decisions/

## Session Startup

When continuing previous development:

1. Read STATUS.md if available.
2. Read relevant entries in TASKS.md.
3. Read relevant migration records.
4. Read related decision records.
5. Inspect actual repository state.
6. Compare documentation with source code.

Do not assume progress documents always match the repository.

If inconsistencies exist, report and reconcile them
using verified evidence.

## Status Tracking

Distinguish:

- Planned.
- In progress.
- Implemented.
- Verified.
- Blocked.
- Deferred.

A task is not verified merely because source code exists.

## Decision Records

Use a decision record for significant decisions involving:

- Public API compatibility.
- Bytecode format.
- Runtime representation.
- Memory management.
- Platform support.
- C23 requirements.
- Compiler requirements.
- Build architecture.
- Language-visible behavior.

Each decision should include:

- Context.
- Decision.
- Reasons.
- Alternatives.
- Consequences.
- Verification requirements.
- Status.

Do not mark a proposed decision as accepted
without appropriate approval.

## Migration Records

For each migrated subsystem record:

- Original Lua files.
- New Leaves files.
- Renamed interfaces.
- Removed compatibility code.
- Modernized constructs.
- Intentional behavior differences.
- Tests executed.
- Remaining work.

## Test Documentation

Record:

- Platform.
- Compiler.
- Build configuration.
- Commands.
- Test scope.
- Results.
- Failures.
- Skipped tests.
- Remaining uncertainty.

Never fabricate test execution.

## Benchmark Documentation

Record:

- Hardware.
- Operating system.
- Compiler.
- Optimization flags.
- Reference implementation.
- Candidate implementation.
- Workload.
- Run count.
- Measurement method.
- Observed results.
- Variability.

Do not present estimates as measured performance.

## Documentation Updates

After a development task:

1. Update affected documentation.
2. Update current status.
3. Mark completed tasks accurately.
4. Add unresolved issues.
5. Record important decisions.
6. Identify the next reasonable task.

Avoid modifying unrelated documentation.

Do not rewrite the entire project history after
every small change.

## Source of Truth

Use the following distinctions:

- User-approved requirements define intended behavior.
- Accepted design decisions define approved architecture.
- Source code defines current implementation.
- Executed tests provide verification evidence.
- Progress documents summarize project state.
- Reference Lua source defines upstream behavior.

If these disagree, report the discrepancy.

## Completion Report

Summarize:

- Documents created.
- Documents updated.
- Decisions recorded.
- Tasks completed.
- Remaining work.
- Documentation inconsistencies.
