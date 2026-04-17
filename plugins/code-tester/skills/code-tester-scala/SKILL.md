---
name: code-tester-scala
description: Scala-specific test-writing skill. Use this whenever the task involves writing, reshaping, or extending tests in Scala — .scala test files, Play controller tests, Akka actor specs, ScalaTest suites, or any Scala test code. This skill prefers over code-tester for any Scala test task and layers Scala conventions (ScalaTest spec style, Mockito integration, async handling, Play test helpers) on top of that generic workflow. Assumes ScalaTest + Mockito on Scala 2.12 + sbt + Play unless the repository signals otherwise. Do not use for non-Scala test work (prefer code-tester). Do not use for non-test Scala work (prefer code-implementer-scala).
when_to_use: Prefer this skill over the generic code-tester any time the task touches Scala tests — writing a new spec, reshaping a hand-off from code-implementer-scala, adding coverage to an existing Scala class, or completing stubbed tests in an existing spec. Also trigger on phrasings like 'write a ScalaTest spec for X', 'add tests for this Play controller', 'test this actor', 'add a FooSpec for Bar', 'TDD this Scala service', or any Scala test-writing request. Do not trigger for non-Scala tests (Python / JavaScript / Go / etc.) or for Scala implementation work (prefer code-implementer-scala).
paths:
  - "**/*.scala"
  - "**/*.sbt"
  - "**/project/build.properties"
---

# code-tester-scala

Scala-specific conventions that layer on top of `code-tester`'s language-agnostic workflow.

## Relationship to `code-tester`

This skill does not restate the generic tester workflow. `code-tester` already owns:

- Relationship to `code-implementer` (hand-off format, 1a / 1b split, test isolation, refactor rigor, Step 5 gate, grounding principles).
- Test-first cadence (new features / bug fixes).
- Characterization-test cadence (existing untested code).
- Reshape-and-push-back on implementer hand-offs.
- AAA structure and the "X does Y when Z" naming philosophy.
- Mocking philosophy (don't mock in units, mock I/O in integration, never mock value / data classes, `verify` liberally, no partial mocks).
- 95% branch coverage target.
- Deterministic inputs, no property-based testing, whole-value assertions.
- Anti-patterns (no sleep / polling, no snapshots, no implementation-detail tests).
- Visibility reduction and the reuse-before-duplicate workflow.
- Framework preference (use what the repo already uses).

Follow all of that unchanged. This skill's job is the Scala-specific layer: spec style and structure, Mockito integration, async handling, Play test helpers, Akka test helpers, assertion syntax, and the rules around stubs and Java interop.

## Spec style & structure

Pick the spec class by the async-ness of the functions being tested:

- **All tested functions are synchronous** → `class FooSpec extends AnyFunSpec with Matchers`
- **Any tested function is asynchronous (returns `Future[_]`)** → `class FooSpec extends AsyncFunSpec with Matchers`

Spec files are named `FooSpec` for a production class `Foo`, one spec file per production class (per the generic tester's rule). `Matchers` is mixed in with `with Matchers`, not imported.

### Organizing tests inside the spec

- **One `describe(...)` block per function under test**, named identically to the function. If the spec exists and a function has no `describe`, add one.
- **One `it(...)` block per scenario**, nested inside the matching `describe`. Each `it` name reads `it("<behavior> when <condition>")` — the subject is implicit from the enclosing `describe`, so the generic "X should Y when Z" shape collapses cleanly here.
- **Stub missing scenarios rather than skipping them.** If you notice a scenario that should exist but doesn't, add `it("<behavior> when <condition>") { ??? }` under the right `describe` block. These are markers for later work, not silent placeholders.

### Pre-existing stubs are in scope

If the spec file already contains a test whose body is `???` or `succeed`, treat it as part of this task and implement it — even if you did not write the stub. Stub tests that nobody came back to fill in are exactly the kind of rot that characterization testing is meant to prevent.

## Mockito (via MockitoSugar)

Use `MockitoSugar` from `scalatestplus-mockito` for the `mock[Foo]` syntax:

```scala
import org.scalatestplus.mockito.MockitoSugar
import org.mockito.Mockito.{when, verify, doReturn, verifyNoInteractions, verifyNoMoreInteractions}
import org.mockito.ArgumentMatchers.{eq => eqTo, any}
```

### `when` vs. `doReturn`

- **Default**: `when(mock.someMethod(args)).thenReturn(result)`.
- **When the mocked method returns `Unit`**: `doReturn(()).when(mock).someMethod(args)`. The `when(...).thenReturn(...)` form actually invokes the mock method during setup, which is awkward and occasionally incorrect for `Unit` returns; `doReturn` avoids that.

### Argument matchers

`ArgumentMatchers.eq` (often aliased `eqTo` to avoid collision with `AnyRef.==`), `any[T]`, and `argThat(...)` are all fair game. No additional Scala-specific rules beyond the generic "pin behavior, not implementation" — use the tightest matcher you can.

### Mocking `com.typesafe.scalalogging.Logger`

`com.typesafe.scalalogging.Logger` is a wrapper around an `org.slf4j.Logger`. Mock the slf4j one and wrap it:

```scala
val mockLogger = mock[org.slf4j.Logger]
val log = Logger(mockLogger)
```

`log` is then a real `Logger` you can pass to production code, while `mockLogger` is the seam for `verify` assertions (`verify(mockLogger).error(any[String])`, etc.).

## Async test handling

`AsyncFunSpec` exists specifically so async tests don't need to block. Use it for any spec that tests `Future`-returning functions:

```scala
class FooSpec extends AsyncFunSpec with Matchers {
  describe("doSomething") {
    it("returns Right(x) when the repository has x") {
      val service = new Service(...)

      service.doSomething(id).map { result =>
        result should be (Right(x))
      }
    }
  }
}
```

The test body returns a `Future[Assertion]` by mapping over the method under test and placing the assertion inside the `map`.

### Rely on ScalaTest's default `PatienceConfig`

The default timeout (150ms) is enough for almost every unit-level test. Override it only for a specific test that genuinely needs longer — and explain the reason inline when you do.

### The `Await.result` fallback

If you are genuinely stuck in `AnyFunSpec` and must exercise an async function — typically a legacy spec not worth migrating as part of this task — `Await.result` is the fallback. **This is the one context in which the Scala skill's `Await.result` anti-pattern does not apply.** The intended path is always `AsyncFunSpec` for async; the fallback exists only so legacy code isn't a blocker. Play's `Helpers.await(...)` is `Await.result` under the hood and is covered by exactly the same rule.

## Play test helpers

- Use `PlaySpec` only when a Play-specific feature genuinely requires it. The default is `AnyFunSpec` / `AsyncFunSpec` with any Play wiring done manually.
- Controller tests use `FakeRequest` together with `status(result)` / `contentAsString(result)` / `contentAsJson(result)` from `play.api.test.Helpers`.
- **Integration tests that need a full application**: instantiate the `Components` class directly and access `.application` on it, rather than building a `GuiceApplicationBuilder`. Direct construction is faster, gives you an explicit DI seam, and avoids Guice's runtime magic.
- **`Helpers.await(...)` is forbidden** in the same way `Await.result` is — it blocks the test thread to collapse a `Future` into a synchronous value. The `AsyncFunSpec` fallback above is the only escape hatch, and it's meant for legacy `AnyFunSpec` code, not for reaching around the async-first design in new tests.

## Akka test helpers

Prefer testing actor behavior via direct message-passing assertions rather than `akka-testkit` when the interaction surface is small. `TestKit`, `TestProbe`, and `ImplicitSender` are available for cases that genuinely need them, but reach for them deliberately — TestKit infrastructure makes it easy to hide untested assumptions behind framework noise.

## Assertions

- **Whole-value assertions.** The matcher verb (`shouldBe`, `should equal`, `should be`, `must`) doesn't matter; asserting the *full expected value* does. A whole-value assertion catches reordering, duplicates, missing items, and wrong contents all at once.
- **Type-only assertions are not enough.** `result shouldBe a [Foo]` or `an [Bar]` hides what `result` actually is. Always match the concrete instance (or structural equality on an ADT case) with its correct values.
- **Prefer whole-value `shouldBe` over `should include` / `should contain`.** The partial-match forms silently miss extras, reorderings, and duplicates.
- **Never use `_` in assertions.** `Right(_)`, `Some(_)`, `List(_, _, x)` — wildcards in assertion positions mean "I stopped caring what's in there," which is the exact opposite of what a test is for.
- **`verifyNoInteractions(mock)` / `verifyZeroInteractions(mock)`** when a mock was constructed but never exercised during the test. A dependency that was wired but never used is usually a smell — either the test doesn't do what it claims, or the production code doesn't need that dependency.
- **`verifyNoMoreInteractions(mock)` at the end** of a test that used a mock. This prevents silent drift where new production calls on the mock slip through without matching assertions.
- **`succeed` is a last resort.** End a test with `succeed` only when it's required to satisfy `AsyncFunSpec`'s `Future[Assertion]` return type and no other assertion can be made. A test that trails off in `succeed` is usually a test that should have stated a stronger claim.

## Java interop

Do not construct Java collections, maps, or `Lists` directly in tests. Construct the Scala equivalent and convert with `.asJava` (from `scala.collection.JavaConverters` on Scala 2.12). This keeps test setup consistent with production-code style, which follows the same rule, and lets the test read like Scala rather than like a Java translation.
