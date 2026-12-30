---
name: tdd
description: Test-driven development. Use when the user wants to build features or fix bugs test-first, mentions "red-green-refactor", or wants integration tests.
---

# Test-Driven Development

TDD is the red → green loop. This skill is the reference that makes that loop produce tests worth keeping: what a good test is, where tests go, the anti-patterns, and the rules of the loop. Every section applies on every cycle: consult them before and during the loop, not after.

When exploring the codebase, read `GLOSSARY.md` (if it exists) so test names and interface vocabulary match the project's domain language, and respect ADRs in the area you're touching. If the project has a test standard, read it too: where it differs from this skill, the project wins. For a game, call the Skill tool with "settled" too: the kind of a test (settled, spec or detail) decides who may change it and what proof it owes, and there `settled` wins over both.

## What a good test is

Tests verify behavior through interfaces, not implementation details. Code can change entirely; tests shouldn't. A good test reads like a specification: "user can checkout with valid cart" tells you exactly what capability exists, and it survives refactors because it doesn't care about internal structure.

See [tests.md](tests.md) for examples and [mocking.md](mocking.md) for mocking guidelines.

## Seams: where tests go

A **seam** is the interface where you observe behavior without reaching inside. Test at two levels, both with your real code:

- **Outer test**: goes through a public entry point and proves a behavior the user cares about, often several rules working together.
- **Rule test**: gives one rule the values it needs and covers its edge cases. The rule may sit below the entry point. When it is buried in a larger function, extract it so that it takes values and returns a result.

Test each edge case once, at the lowest level that can show it.

**Agree the outer tests first.** Before writing one, confirm with the user the entry point, the behavior and the expected result, with a one-line note on what the test catches and misses. An approved spec or ticket that states them is that confirmation. Who may change an expectation later depends on the kind of test, as `settled` says. You choose the rule tests yourself.

When the shape of that interface is itself in question (how deep the module is, where the seam belongs, what the interface should expose), call the Skill tool with "codebase-design" for the vocabulary. It is the shared source of the module, interface, depth, seam, adapter, leverage and locality terms, and it is a reference to consult, not a session to run.

## Anti-patterns

- **Implementation-coupled**: mocks internal collaborators, reaches into private methods, or verifies through a side channel (querying the database instead of using the interface). The tell: the test breaks when you refactor but behavior hasn't changed.
- **Tautological**: the assertion recomputes the expected value the way the code does (`expect(add(a, b)).toBe(a + b)`, a snapshot derived by hand the same way, a constant asserted equal to itself), so it passes by construction and can never disagree with the code. Expected values must come from an independent source of truth: a known-good literal, a worked example, the spec.
- **Horizontal slicing**: writing all tests first, then all implementation. Bulk tests verify _imagined_ behavior: you test the _shape_ of things rather than user-facing behavior, the tests go insensitive to real changes, and you commit to test structure before understanding the implementation. Work in **vertical slices** instead: one test → one implementation → repeat, each test a **tracer bullet** that responds to what the last cycle taught you.

## Rules of the loop

- **Red before green.** This binds settled and spec tests; for a detail test the proof is your choice. Write the failing test first, check that it fails for the right reason, then write only enough code to pass it. Don't anticipate future tests or add speculative features.
- **One slice at a time.** One seam, one test, one minimal implementation per cycle.
- **Refactoring is not part of the loop.** Extracting a buried rule so that it can be tested is the exception: do it while the existing tests are green. All other refactoring belongs to the review stage (see the `code-review` skill), not the red → green implementation cycle.
