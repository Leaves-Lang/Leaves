# Leaves Review Checklist

## General

- [ ] The task scope is clear.
- [ ] Changes match the intended design.
- [ ] No unrelated rewrites are included.
- [ ] Existing user changes are preserved.
- [ ] Original license notices are preserved.
- [ ] Reference Lua source remains unchanged.
- [ ] New dependencies are justified.

## Naming

- [ ] Public API uses lv_.
- [ ] Auxiliary API uses lvL_.
- [ ] Native module entries use lvopen_.
- [ ] Public macros use LV_.
- [ ] Build options use LEAVES_.
- [ ] Product branding is consistent.
- [ ] Script suffixes use .leaf.
- [ ] Bytecode suffixes use .leafc.
- [ ] Upstream attribution is preserved.

## Source Style

- [ ] Lua-style formatting is preserved.
- [ ] Two-space indentation is used.
- [ ] Function declaration style is consistent.
- [ ] Function call style is consistent.
- [ ] Comments are in English.
- [ ] Meaningful original comments remain.
- [ ] No unnecessary formatting changes exist.

## C23 Correctness

- [ ] New features are supported by required compilers.
- [ ] Required standard library facilities are detected.
- [ ] Integer conversions are intentional.
- [ ] Signed overflow is not introduced.
- [ ] Shift counts are valid.
- [ ] Pointer arithmetic is valid.
- [ ] Alignment requirements are preserved.
- [ ] Initialization is complete.
- [ ] Attributes match real function contracts.
- [ ] constexpr objects preserve intended semantics.
- [ ] bool conversion preserves value meaning.
- [ ] nullptr usage is appropriate.

## Macros

- [ ] Arguments retain required evaluation behavior.
- [ ] Side effects are preserved.
- [ ] Short-circuit behavior is preserved.
- [ ] Lvalue operations still work.
- [ ] Constant expressions remain valid.
- [ ] Debug assertions remain meaningful.
- [ ] Caller-local control flow is preserved.

## Memory

- [ ] Runtime allocator is used correctly.
- [ ] Ownership is explicit.
- [ ] Allocation size arithmetic is valid.
- [ ] Reallocation references are restored.
- [ ] Failure paths are handled.
- [ ] Memory accounting remains correct.
- [ ] Temporary objects remain reachable.
- [ ] Stack pointers remain valid.
- [ ] Resource cleanup handles runtime errors.

## Garbage Collection

- [ ] Required barriers are preserved.
- [ ] Collector-visible objects are initialized.
- [ ] Traversal remains correct.
- [ ] Generational relationships remain valid.
- [ ] Weak reference behavior is preserved.
- [ ] Finalization behavior is preserved.
- [ ] Open upvalues remain valid.
- [ ] Collector mode changes remain supported.

## Compiler

- [ ] Lua 5.5.1 syntax is preserved.
- [ ] Token boundaries remain correct.
- [ ] Scope rules remain correct.
- [ ] Register lifetimes remain valid.
- [ ] Jump targets remain valid.
- [ ] Multiple result behavior remains correct.
- [ ] Constant folding preserves semantics.
- [ ] Closure resolution remains correct.
- [ ] Debug metadata remains consistent.
- [ ] Bytecode definitions remain synchronized.

## VM

- [ ] Instruction semantics are preserved.
- [ ] Opcode decoding remains correct.
- [ ] Program counter updates remain correct.
- [ ] Register access remains valid.
- [ ] Metamethod dispatch remains correct.
- [ ] Numeric behavior is preserved.
- [ ] Multiple returns remain correct.
- [ ] Tail calls remain correct.
- [ ] Coroutine behavior remains correct.
- [ ] Error propagation remains correct.
- [ ] Debug hooks remain observable.

## Standard Library

- [ ] Function names remain compatible.
- [ ] Argument behavior is preserved.
- [ ] Result counts are correct.
- [ ] Stack discipline is correct.
- [ ] Binary strings are supported.
- [ ] Error behavior is preserved.
- [ ] Platform differences are intentional.

## Modules

- [ ] Search paths are correct.
- [ ] Module caching is preserved.
- [ ] Native entry symbols are correct.
- [ ] Dynamic library lifetime is correct.
- [ ] Environment variables use Leaves naming.
- [ ] Bytecode module behavior is documented.

## Platform

- [ ] Windows builds are considered.
- [ ] Linux builds are considered.
- [ ] macOS builds are considered.
- [ ] LLP64 and LP64 differences are handled.
- [ ] Platform-specific APIs are localized.
- [ ] Unicode path behavior is appropriate.
- [ ] Public symbol visibility is correct.
- [ ] Internal headers do not collide with standard headers.

## Testing

- [ ] Affected targets compile.
- [ ] Applicable tests were executed.
- [ ] Failures are documented.
- [ ] Missing tests are identified.
- [ ] Regression tests cover corrected behavior.
- [ ] Differential results are understood.
- [ ] Sanitizer results are reviewed when relevant.

## Performance

- [ ] Performance claims have measurements.
- [ ] Baseline configuration is comparable.
- [ ] Outputs were verified.
- [ ] Measurement variability is considered.
- [ ] No unsafe optimization flags are introduced.
- [ ] Hot-path complexity is justified.

## Documentation

- [ ] Relevant design documents are current.
- [ ] Migration records are current.
- [ ] Progress records are accurate.
- [ ] Intentional compatibility differences are documented.
- [ ] Unverified behavior is not presented as verified.

## Checklist Applicability

Apply only relevant sections to the current change.

Mark non-applicable items explicitly when producing
a formal review report.

Do not treat an unchecked unrelated section as a
confirmed implementation defect.
