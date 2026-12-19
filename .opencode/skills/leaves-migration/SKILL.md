---
name: leaves-migration
description: Manage incremental migration from the original Lua 5.5.1 implementation to Leaves. Use when importing upstream source, reorganizing files, migrating subsystems, establishing reference builds, tracking migration progress, or validating behavioral equivalence.
---

# Leaves Migration

## Objective

Transform Lua 5.5.1 into Leaves through controlled,
incremental, and verifiable changes.

Preserve the original implementation as a behavioral reference.

## References

Read as needed:

- references/migration-phases.md
- references/file-mapping.md

Read relevant project progress:

- docs/progress/STATUS.md
- docs/progress/TASKS.md
- docs/progress/MIGRATION.md
- docs/progress/KNOWN_ISSUES.md

## Migration Philosophy

Separate the following concerns:

1. Source import.
2. Build system replacement.
3. File relocation.
4. Symbol renaming.
5. Branding.
6. C23 modernization.
7. Behavior-sensitive refactoring.
8. Performance optimization.

Do not combine all concerns into a single change.

A behavior difference should be traceable to a small
and understandable set of modifications.

## Reference Implementation

The original Lua 5.5.1 source is read-only.

Preferred location:

    reference/lua-5.5.1/

Verify:

- Actual source version.
- Source tree completeness.
- Original copyright notices.
- Existing build configuration.
- Available test infrastructure.

Establish a reference build using isolated build artifacts.

Never build the reference from modified Leaves source.

Never modify original reference source to make a test pass.

## Migration States

Use the following states:

- NOT_STARTED
- ANALYZED
- IMPORTED
- RELOCATED
- RENAMED
- MODERNIZED
- VERIFIED
- BLOCKED

Record migration and verification independently where needed.

Do not mark a subsystem as VERIFIED solely because
it compiles.

## Before Migrating a File

1. Read the original file.
2. Inspect its header dependencies.
3. Inspect its relevant callers.
4. Identify exported symbols.
5. Identify internal macros.
6. Identify runtime invariants.
7. Identify platform branches.
8. Identify relevant tests.
9. Check the migration mapping.
10. Check whether the destination already exists.

Never overwrite an existing implementation without
inspecting user changes.

## File Relocation

When relocating files:

- Preserve file contents as closely as practical.
- Preserve original comments.
- Preserve copyright notices.
- Update include paths.
- Update build manifests.
- Update generated dependencies.
- Verify compilation.

Avoid semantic refactoring during relocation.

## Symbol Migration

Use the leaves-naming skill.

Maintain an explicit mapping for renamed identifiers.

Separate:

- Public API symbols.
- Internal API symbols.
- Public macros.
- Internal macros.
- Header guards.
- Environment variables.
- Native module entry points.
- Diagnostic messages.
- License text.

Do not perform unrestricted text replacement.

## C23 Modernization

Use the leaves-c23 skill.

Modernize a subsystem only after its current behavior
is understood and relevant baseline tests exist.

Keep high-risk semantic changes separate from
mechanical modernization.

## Differential Verification

Where applicable compare:

- Standard output.
- Standard error.
- Exit status.
- Return values.
- Language-visible side effects.
- Generated data.
- Numeric behavior.
- Coroutine behavior.
- Error behavior.

Account for intentional differences:

- Product name.
- Version strings.
- Script paths.
- Module paths.
- File extensions.
- C API names.
- Bytecode signature.

Do not normalize differences without understanding them.

## Incremental Scope

Unless explicitly requested otherwise:

- Migrate one coherent subsystem at a time.
- Avoid broad source rewrites.
- Keep each change reviewable.
- Stop when an unresolved design decision affects correctness.
- Record blockers.
- Do not silently invent missing requirements.

## Verification Failure

When a migration introduces a failure:

1. Preserve the failing test case.
2. Compare with the reference implementation.
3. Identify the smallest relevant change.
4. Determine whether the difference is intentional.
5. Correct the implementation if possible.
6. Re-run affected tests.
7. Record unresolved issues.

Do not hide failures by changing expected behavior.

## Progress Updates

Update relevant project documents:

- Source file mappings.
- Migration status.
- Completed work.
- Verification results.
- Remaining work.
- Known limitations.

## Completion Report

Report in Chinese:

- Migrated files.
- Original and destination paths.
- Renamed symbols.
- Intentional behavior differences.
- Build results.
- Test results.
- Unresolved issues.
- Recommended next task.