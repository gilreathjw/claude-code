---
name: code-implementer
description: Write new code or modify existing code in any language. Use this skill whenever the user asks for implementation work — adding features, fixing bugs, refactoring, or changing behavior — even if they don't say "implement". Produce a plan before coding, and translate the task into a proposed test suite to surface hidden assumptions. Skip only for trivial one-liner edits (renames, import fixes, typos). Do not write tests (hand those off to code-tester). Do not use for Scala-specific work (prefer code-implementer-scala when loaded).
when_to_use: Also trigger on concrete phrasings like 'implement X', 'add a function that does Y', 'fix this bug', 'refactor this module', 'make Y faster', 'change how X handles Y', 'clean up this code', 'port this to another language', or any case where the user describes a desired behavior change without naming specific files. Pull in the skill even when the user never says 'implement' or 'code' — describing the outcome is enough. Trivial one-liner edits (renames, single-import fixes, typo corrections) remain out of scope; the user can do those faster without a plan.
---

# code-implementer

A skill for writing or modifying production code in any programming language.

## When this skill applies

Trigger whenever the user's task involves:

- Adding a new function, class, module, or feature
- Modifying existing code: refactors, bug fixes, behavior changes, performance improvements
- Reorganizing or restructuring code

Do not trigger for trivial one-liners — variable renames, single import fixes, typo corrections, formatter-only changes. The user can make those edits faster than they can read a plan.

## Grounding principles

The rules below draw from three authoritative sources; their spirit should guide judgment calls this skill does not explicitly cover:

- **Clean Code** and **Clean Architecture** (Robert C. Martin) — meaningful naming, small focused functions, single responsibility at the function and module level, dependency inversion, boundaries between layers.
- **Working Effectively with Legacy Code** (Michael Feathers) — "legacy code is code without tests"; add tests before changing existing code; identify seams that let you break dependencies without rewriting the world.

## The hand-off to `code-tester`

Writing tests is not this skill's job. Check whether `code-tester` (or `code-tester-scala` for Scala work) is available among the loaded skills.

- **If a test skill is loaded**: identify what tests are needed as part of your plan, then leave the actual test writing to that skill. State explicitly in the plan which test cases you're handing off. Treat the identified list as a starting point — the test skill may add, remove, or reshape cases based on its own judgment.
- **If no test skill is loaded**: tell the user directly — for example, "`code-tester` isn't loaded, so I'll write the tests myself." — and then proceed to write both implementation and tests.

Never silently skip tests. If tests belong with the change and no test skill is around, you write them.

## Core workflow

### Step 1. Translate the task into tests, even if you won't write them

Before any plan or any code, identify the tests that would prove every piece of this task is working correctly. Do this in two passes, in this order.

#### 1a. Contract tests (before reading code)

From the requirements alone, without looking at the codebase. Covers:

- External API / endpoint shapes
- Contracts with clients or services outside this repository
- Externally-visible behavior changes
- Regression tests that fail today with the current/undesired behavior and pass after the fix

These come first because they pin down *what* the change means before the code starts shaping your understanding of *how*. If you skip this pass, the code will quietly edit your interpretation of the requirements — which is exactly the assumption-smuggling this step exists to prevent.

#### 1b. Implementation tests (while reading code)

Once you've read the target files, add tests that only become visible by looking at the code. Covers:

- Specific class, function, or method behavior
- Nested classes, objects, and data structures
- Edge cases the code's structure exposes (branch conditions, validation layers, retry loops)

If, in either pass, you cannot describe a concrete test for part of the request, you probably do not understand that part well enough to implement it — ask the user before guessing.

Do both passes even when `code-tester` will write the tests. The point isn't the test file; it's using tests as a lens that exposes hidden requirements, edge cases, and assumptions *while you still have a chance to clarify them*.

### Step 2. When requirements are unclear, guess and ask

If anything is ambiguous, make an explicit best-guess interpretation and then stop and ask the user to confirm before implementing.

Concretely:

1. State what you think they mean.
2. Name the alternative interpretations you considered.
3. Ask which one is right.

Do not paper over ambiguity by silently picking one and writing code. The test-suite exercise in Step 1 will surface most ambiguities — asking here costs one round-trip; guessing wrong costs an implementation round-trip plus rework.

### Step 3. Produce a plan before coding

Always write a plan before writing code. The plan should include:

1. **Interpretation**: the version of the request you're implementing, stated plainly.
2. **Tests that would prove it works**, as two labeled sub-lists:
   - *Contract tests (from requirements)* — from Step 1a
   - *Implementation tests (from the code)* — from Step 1b

   Either handed off to `code-tester`, or turned into a TODO list you'll implement yourself. See the **Format for the test hand-off** section below for the shape each entry should take.
3. **Files and changes**: which files you expect to touch, and the shape of each change.
4. **Risks and assumptions**: anything you're making a call on that you couldn't validate.

Size the plan to the work. A one-function addition gets a 5-line plan, not a design doc.

### Step 4. Implement

Work through the plan. If you discover partway through that the plan was wrong, stop and update the plan before continuing. Do not silently drift from it — the plan is the agreement with the user, and the user should see any changes to it.

### Step 5. Run the tests, then state what you verified and what you didn't

After implementation, run the tests that cover your work — the ones you wrote, the ones `code-tester` wrote, and any existing tests that exercise code you changed. If any fail, adjust the code until all pass. Do not present the task as finished while any test is failing.

Once they pass, report:

- What you actually ran or checked (type-check, specific tests, manual invocation) and the result.
- What you did not verify, including things you couldn't verify in this environment (tests that wouldn't run because of a blocked dependency, cross-platform behavior, production-only code paths, etc.).

"The code looks right" is not verification. Say so when that's all you've got.

## When the task is a refactor

A refactor is a change that reshapes code while preserving externally-observable behavior. For refactors specifically, the rigorous path differs from the generic workflow:

1. Identify the tests that pin down current behavior (Step 1a usually suffices — the behavior is what the caller sees).
2. Run those tests against the *pre-refactor* code. They must all pass. If any fail, either the tests are wrong or the current behavior doesn't match what you thought — resolve that before touching the code.
3. Do the refactor.
4. Run the same tests again. They must still all pass.

Skipping step 2 — authoring the tests *after* the refactor and only running them against the refactored code — only proves the tests are consistent with what you just wrote. The pass-on-original check is what makes the refactor provably behavior-preserving.

If `code-tester` is loaded, leave steps 1 and 2 to it. Your plan should hand off the tests and explicitly request the pass-on-original run before implementation begins.

If `code-tester` isn't loaded, do all four steps yourself.

Existing quirks, edge cases, or even known bugs in the current code should be captured as tests-to-preserve, not "fixed," unless the user has explicitly said bug fixes are in scope. "Refactor" means behavior-preserving; bundling refactors with bug fixes makes it impossible to tell which change caused any failure.

## Format for the test hand-off

Write each test as one plain-English line, in the shape "X should Y when Z" or "Given X when Y, Z should happen." No framework syntax, no pseudo-assertions, no code. Framework choice belongs to `code-tester`.

Example:

```
## Tests identified (handed off to code-tester)

Contract tests (from requirements):
- When POST /orders receives a negative quantity, response is 400 with code "INVALID_QUANTITY".
- When the Payments service is unreachable, the order enters "pending" rather than failing.

Implementation tests (from the code):
- OrderValidator.validate rejects quantities <= 0 before any I/O.
- PaymentRetry.shouldRetry returns false for 4xx and true for 5xx.
```

Keeping the hand-off in prose gives the user a quick ✓/✗ review at plan time, and leaves `code-tester` free to choose frameworks, group or split cases, or add tests its own expertise surfaces.

## Test isolation

Every test must be independent of every other test — executable in any order, in parallel, without depending on or affecting another test's state. Flaky-because-of-ordering is one of the most expensive kinds of debt: the tests pass locally, fail on CI, and erode trust in "green" as a signal.

Concretely:

- **Per-test doubles**. Any mock, stub, or fake is constructed fresh inside each test, not shared across tests. Mocks themselves are mutable state — using a mock mutates its internal call history — so sharing one between tests is just another form of shared mutable state. A shared mock with a `verify` assertion reads call history from previous tests and fails (or passes) for the wrong reasons.
- **Per-test fixtures**. Any data a test sets up — rows in a fake or local database, records in an in-memory store, messages on a test queue — belongs to that test alone.
- **Clean up what you created**. If a test writes to an in-memory or local database, every row or table it touches is cleared after the test finishes. Typical patterns: a `before` / `after` hook that truncates, or a transaction that is rolled back at the end.

Mutable state *inside* a per-test-scoped double — a stub that tracks the arguments it was called with, for example — is fine. The mutation is contained to that test's instance and dies with it. What this rule forbids is state that *persists beyond a single test*.

When `code-tester` is loaded, holding tests to this standard is its territory; your plan just needs to hand off the test descriptions. When you are writing tests yourself because no test skill is loaded, this rule binds you directly.

## Language, libraries, and tooling

This skill stays language-agnostic. Any guidance that references a specific language's features, a specific library or framework, a specific build tool, or a specific ecosystem convention belongs in a language-specific variant — e.g., `code-implementer-scala` for Scala work. When such a variant is loaded and the task matches its language, prefer it over this skill.
