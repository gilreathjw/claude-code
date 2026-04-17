---
name: code-tester
description: Write tests for production code in any language. Use this skill whenever tests need to be written — receiving a hand-off from code-implementer, adding coverage to existing code, or running a test-first workflow for a new feature or bug fix. For new work, tests are written BEFORE the code that makes them pass (TDD); for refactors, follow code-implementer's refactor-rigor section instead. Do not use for non-test implementation work (code-implementer owns that). Do not use for Scala-specific test work (prefer code-tester-scala when loaded).
when_to_use: Also trigger on phrasings like 'write tests for X', 'add test coverage for Y', 'test this function', 'TDD this', 'increase branch coverage', 'what should we test here', 'add a spec for Z', or whenever code-implementer's plan lists specific test cases to be written. Pull in the skill whenever test-writing is the task, even when the user's word is 'implement' but the scoped work is the tests. Do not trigger for language-specific test-framework choices (ScalaTest, pytest, Jest, etc.) — those belong in the language-specific variants.
---

# code-tester

A skill for writing tests for production code in any programming language.

## Relationship to `code-implementer`

This skill does not restate the generic implementer workflow. `code-implementer` already owns:

- The hand-off format ("X should Y when Z") and the 1a / 1b test-identification split.
- Test isolation (per-test doubles, per-test fixtures, clean up, per-test-scoped stub state is fine).
- Refactor rigor — tests pass on the pre-refactor code, then refactor, then still pass.
- Verification honesty (Step 5) — which is also where the full test suite gets run.
- Grounding principles (Clean Code / Clean Architecture / Working Effectively with Legacy Code).

Follow all of that. This skill's job is what the implementer hand-off does not cover: the test-first cadence, test structure, mocking philosophy, coverage target, assertion style, test-writing workflow, and rules around reuse and visibility.

## Test-first: write failing tests before the code that will pass them

For new features and bug fixes, tests are written **first** — before the production code that makes them pass exists, or before a bug is corrected. The tests must be **failing** when written; that is how you prove they test what you think they test.

The cadence:

1. Take the implementer's test list and reshape it (see the next section).
2. Write the tests. Run them. They must fail — ideally with messages that match the intended behavior.
3. Hand control back to `code-implementer` to write the implementation until the tests pass.

Tests authored *after* the code already passes them are not specifications — they describe what happens to be true now, not what should be true. **For new features and bug fixes, never write tests after the implementation is already in place.** Refactors are the exception: the implementer's refactor-rigor section covers them because the point there is to *preserve* current behavior, which means pinning it with tests that pass today.

## Adding tests to existing untested code

Not every testing task is test-first or a refactor. When the job is to add a safety net to code that already works but has no tests, the cadence is different from both:

- The code already exists and (presumably) passes.
- Tests written now will pass immediately — they pin down current behavior rather than specify new behavior.
- This is sometimes called **characterization testing** (Feathers) — the tests document what the code does today, giving you something to stand on before the next change.

These are a legitimate third category, distinct from test-first (for new code) and refactor-rigor (for behavior-preserving rewrites). When you're writing them:

- **Acknowledge the category explicitly** in your plan, so it's clear you're not pretending these are specifications for new behavior.
- Still hold to the coverage target (95% branch) and every other rule in this skill — AAA, naming, isolation, no sleeps, no implementation-detail tests.
- Your hand-off note should name which behaviors are now pinned, and which are newly safe for a future change to touch.

The skill's rule against after-the-fact tests for new features still applies. Do not use the characterization cadence as a shortcut around test-first when the code didn't exist yet — that's a different scenario with different consequences.

## Receiving a hand-off from `code-implementer`

The implementer produces a plain-language test list split into contract (1a) and implementation (1b) cases. Use it as a starting point, but you are free — and expected — to reshape it:

- **Merge duplicates** where two lines describe the same behavior.
- **Split** a line into multiple when it bundles distinct behaviors.
- **Drop** a test that asserts on implementation details not externally observable.
- **Add** tests the implementer missed — especially gaps surfaced by reading existing tests.

Push back explicitly (not silently). Tell the user which cases you added, dropped, or reshaped, and why.

## Structure: Arrange-Act-Assert

Each test has three sections, clearly separated (blank line, comment, or both — whichever reads best for the language):

1. **Arrange** — set up inputs, fixtures, mocks, the subject under test.
2. **Act** — invoke the behavior being tested.
3. **Assert** — verify the outcome.

Multiple Acts or multiple Asserts against independent behaviors inside a single test is a signal to split into separate tests.

### Naming

Name each test **"X should Y when Z"** — the subject, the behavior, the condition. A reader scanning failing-test output should know from the names alone what broke.

### One file per production class

Each test file tests exactly one production class. If that would produce an unmanageable test file, the signal is that the production class should be split — raise it, don't paper over with a sprawling test suite.

## Mocking philosophy

- **In unit tests**, err on the side of **not** mocking. Real objects exercise real behavior; mocks assume you already know the behavior you are testing against.
- **In integration tests**, err on the side of mocking dependencies that perform **I/O** — databases, HTTP clients, message queues, filesystems. The network is not a unit-test concern.
- **Never mock value objects or data classes.** They are cheap to construct and have no behavior worth stubbing.
- **`verify` call-count assertions are used liberally.** When a test cares that something was called — or called exactly N times, or in a particular order — assert it. Over-verification is safer than under-verification.
- **Partial mocks, spies, and "real object with one method mocked" are avoided.** If you need one, the design is usually telling you the collaborator should be split into smaller pieces.

## Coverage

Target **95% branch coverage** on the code you wrote or changed. But coverage is a *symptom* of good tests, not the goal: tests exist to pin down behavior; the coverage number follows.

"Don't test the framework or library itself" is the default — you are not the ScalaTest maintainer, the Django maintainer, etc. But you **do** test the *effects* a framework or library has on your own code. If Play's body-binding reshapes what reaches your controller logic, that shape is part of your contract and you test it.

## Test data

Inputs are **strictly deterministic.** No `Random.nextInt()`, no `System.currentTimeMillis()`, no wall-clock `Instant.now()` without injection. Inject clocks and random sources so tests are reproducible.

Property-based testing is not part of the standard toolkit here; prefer example-based tests with explicit cases.

## Assertions

- **Trust the framework's default failure diff.** No required custom failure messages — the framework's diff is usually clearer than whatever you would write, and custom messages go stale.
- **No soft / accumulating assertions.** A failing test stops on the first failed assertion; otherwise the test is really multiple tests glued together and should be split.
- **For collections, assert the entire expected value** — not size plus spot-checks. `result shouldBe List(a, b, c)` catches reordering, duplicates, and missing items; `result.size shouldBe 3` + `result should contain (a)` does not.

## Anti-patterns

- **No `sleep`, `Thread.sleep`, `setTimeout`, `Await.*`, or polling waits.** Timing-dependent tests are flaky tests. If a test must wait for something, use the framework's event hooks, futures, or callbacks — not a sleep that "usually works."
- **No snapshots or golden files** except for large opaque outputs where asserting the full structure inline would be unreadable (e.g., a rendered PDF's byte-level match).
- **No testing of implementation details** that are not externally-observable contracts — private method call counts, internal field values that don't influence return values, implementation-specific call sequences that a refactor should be free to change.

## External test fixtures (databases, queues, etc.)

A concrete form of the isolation rule for tests that require real-ish external state:

- **Create the tables, collections, queues, or equivalent inside the test** that needs them.
- **Clean up at the end** — drop the tables, delete the records, or truncate, whichever is cheaper.
- Do not rely on state existing from a prior test, a schema created at class-setup time that outlives individual tests, or any other shared fixture.

## Before writing a new test: look at what exists

- **Use existing class members.** If the class under test already exposes a helper, use it. Don't reinvent helpers that already exist.
- **Read existing tests** both to avoid duplicating coverage and to find gaps — cases the existing tests imply but don't cover.
- **Eliminate duplication across existing tests** by lifting shared setup to a broader scope, then making the moved-up declaration as private as possible.

## Reducing visibility

When you notice a member whose access is wider than its actual use — a `public` method called only from within its class, a `protected` helper used by only one subclass, a test-class field referenced in a single test — **reduce it to the minimum necessary visibility.** This applies to **production class members as well as test-class members.**

Verify all tests still pass after the change; an external caller you missed will fail either compilation or a test, revealing itself. This is the one kind of change this skill makes to production-code signatures. **It does not extend to changing what any function does.**

## Writing new tests: workflow

Once the hand-off is reshaped and existing state is understood, write the tests. Hold to these rules:

- **Identify the function (or method) under test.** You may reduce its access modifier if appropriate; you must never change what it does — no edits to its body, and no overriding it in a subclass or anonymous instance used for testing. Stubbing the function under test doesn't test it; it tests the stub.
- **Decompose into discrete steps.** One test function per behavioral step, plus any helper functions needed to tie them together or construct common inputs.
- **Imports go at class level, never inside a test function.** Function-level imports hide dependencies from anyone skimming the file.
- **Reuse existing in-scope instances** of non-mocked objects before constructing a new one.
  - If a suitable instance exists only in another test's scope, move the declaration to the smallest scope that covers both uses and mark it `private` (or equivalent).
  - If no reusable instance exists, create one at the minimum necessary scope.

## Cleanup after writing

- **No comments** in test code except when they explain a complicated business decision — why this edge case matters, why this constant, why this particular ordering. Code-explaining-code comments (`// set up the input`, `// call the method`) add nothing the test structure doesn't already convey.
- **Eliminate duplication** in the tests you wrote. If the same setup appears three times, extract it. If a pattern appears across many tests, consider whether a shared helper (at class or file scope) reduces noise.
- **Eliminate duplication** in existing tests the new work touches. If you find three places that could be one, consolidate while you're there — but keep scope to what the task reasonably covers.

## Language, libraries, and tooling

This skill stays language-agnostic. Anything referencing a specific language's features, a specific test framework or library, a specific assertion syntax, or a specific runner belongs in a language-specific variant — e.g., `code-tester-scala` for Scala work. When such a variant is loaded and the task matches its language, prefer it over this skill.

When no language-specific variant is loaded and you need to pick a test framework:

1. **Use what the repo already uses.** If any existing tests use a framework, or the repo's dependencies declare one (e.g., `pytest` in `requirements.txt`, `jest` in `package.json`), use that — mixing frameworks in one repo is a cost nobody should have to pay.
2. **If nothing is pinned**, prefer the language's standard / stdlib option (`unittest` for Python, `testing` for Go, etc.) over one that requires installation. Installing a new test framework is an environment change worth asking about before taking, not doing silently.
