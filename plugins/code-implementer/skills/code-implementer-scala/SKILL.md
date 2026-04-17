---
name: code-implementer-scala
description: Scala-specific implementation skill. Use this whenever the task involves writing or modifying Scala code — new features, bug fixes, refactors, or behavior changes in .scala files, Play controllers, Akka actors, sbt builds, or any codebase where Scala is the working language. This skill prefers over code-implementer for any Scala task and layers Scala-specific conventions on top of that generic workflow. Assumes a Scala 2.12 + sbt + Play stack unless the repository signals otherwise. Do not use for non-Scala languages (prefer code-implementer). Do not write tests — hand those off to code-tester-scala.
when_to_use: Prefer this skill over the generic code-implementer any time the task touches Scala — .scala files, an sbt build, a Play controller, an Akka actor, a case class, a trait, or any Scala library code. Also trigger on phrasings like 'add a Play endpoint for X', 'fix this Scala service', 'refactor this actor', 'update the sbt build', 'change how this case class handles Y', or any Scala-coded behavior change the user describes without naming files. Do not trigger for non-Scala work or for trivial one-liner edits.
paths:
  - "**/*.scala"
  - "**/*.sbt"
  - "**/project/build.properties"
---

# code-implementer-scala

Scala-specific conventions that layer on top of `code-implementer`'s language-agnostic workflow.

## Relationship to `code-implementer`

This skill does not restate the generic workflow. `code-implementer` already owns:

- Plan-before-coding (Step 3 of the generic skill)
- Guess-and-ask on ambiguity (Step 2)
- The 1a / 1b test-identification split (Step 1)
- The hand-off format for tests
- Refactor rigor (tests first → pass-on-original → refactor → pass-again)
- Step 5 verification honesty

Follow all of that unchanged. This skill's job is the Scala-specific layer below: stack assumptions, style, error handling, implicits, anti-patterns, and the one preferred pattern.

## Assumed stack

Unless the repository clearly dictates otherwise, assume:

- **Scala**: 2.12.x. The `given` / `using` Scala 3 syntax does not exist here; use `implicit` where the minimize-implicits rules below allow it.
- **Build**: sbt.
- **Application framework**: Play.
- **Logging**: `com.typesafe.scalalogging.Logger`, used alongside `com.iheart.logging` artifacts.
- **Test framework**: ScalaTest + Mockito. *(Awareness only — test authoring belongs to `code-tester-scala`.)*
- **Formatter**: scalafmt.

If the repo uses something different — a different logger, Scala 2.13, ZIO as a core abstraction — match what is already there rather than imposing these assumptions.

## Default to existing conventions

Before introducing a new library, a new pattern, or a stylistic shift: check what the repo already does, and prefer that. Cats and ZIO are the most important case — only reach for them when they are already present in the build *or* when the task genuinely cannot be solved without them. Do not pull effect systems in speculatively.

This rule overrides everything else in this skill **except the anti-patterns section**. Even in a repo that already has `null`, `var` as a field, `Option.get`, `Await.result`, or `.asInstanceOf` sprinkled throughout, do not add new instances — the existing ones can stay untouched when they are out of scope, but never propagate the pattern.

## Object-oriented design, functional methods

Keep Scala code object-oriented at the architectural level — use classes, objects, and traits to organize dependencies and responsibilities — and functional inside individual methods.

"Functional inside" means: prefer pure functions, avoid side effects that are not reflected in the return type, and avoid mutable state that escapes a method. This gives you deterministic, easily-unit-testable methods without forcing the whole architecture into tagless final or a strict effect monad.

The "best of both worlds" shape is an OO skeleton that is familiar to anyone who has written Scala or Java, with pure methods inside that are trivial to test.

## Error handling

For **new or refactored downstream functions**, prefer:

```
def someOperation(...): Either[DomainError, A]
```

Where `DomainError` is a sealed trait / ADT specific to the domain, and `A` is the success payload. The contract is: downstream functions *return* errors; callers are the ones that log, translate, or propagate. Do not log inside a function that is also returning an error — that double-reports the failure.

When the function is effectful (returns a `Future`), the shape is `Future[Either[DomainError, A]]` rather than mixing error channels.

For **existing functions** that use a different shape (throwing exceptions, returning `Try`, returning a bare `A` with exceptions on failure): leave them alone. Do not switch error-handling shapes as a side effect of another task — it is too invasive to slip in, and the refactor-rigor section in `code-implementer` requires deliberate scoping.

If the task genuinely requires aligning error handling across existing and new code, treat that as an explicit refactor and follow the refactor-rigor guidance.

## Implicits — minimize

Scala 2.12 implicits are powerful and invisible-at-call-site. That invisibility is the exact property that hides wiring bugs and makes tests harder to set up. Minimize them.

The only categories allowed as `implicit` in new code:

1. Formatters, serializers, and deserializers (Play JSON `Format`/`Reads`/`Writes`, Circe codecs, etc.).
2. `akka.actor.ActorSystem`.
3. `akka.actor.Scheduler`.
4. `scala.concurrent.ExecutionContext`.
5. `com.iheart.playpal.timing.Timed`.
6. `com.iheart.<package-path>.Clock`.
7. `com.typesafe.scalalogging.Logger`.

These categories earn their implicit status because they are either standard infrastructure (Akka, `ExecutionContext`, logging) or pervasive plumbing (serializers, clocks) where explicit passing would be pure noise at every call site. `ExecutionContext` in particular is universal in Scala 2.12 `Future`-based code — threading it explicitly through every method would drown the signal at every signature.

Everything else — configurations, clients, services, domain utilities — takes an **explicit parameter**. A caller who cannot tell from the signature what a function depends on is a caller who cannot write a clean test for it.

If existing code already uses implicits beyond this list, you may follow that convention *within those files* when editing them — but do not expand the pattern into new code.

## Anti-patterns — stop if you catch yourself writing these

These are hard stops for **new code**, not a directive to go hunt existing instances:

- `null` — use `Option` instead.
- `var` outside a fully-encapsulated function block — `val` and immutable updates are the default. `var` is tolerable only as an implementation detail of a single method, never as shared state on a class or object.
- `Option.get` — use pattern matching, `getOrElse`, `fold`, or `map` / `flatMap`.
- `Await.result` — prefer async all the way through. `Action.async` in Play, `Future`-returning methods, and threading `ActorSystem` / `ExecutionContext` as implicits (per the implicits rule above) are the expected path.
- `.asInstanceOf[...]` — the type system is there for a reason; casting silently defeats it.

If you find yourself reaching for one of these, stop. Either restructure the code to avoid the need, or raise the constraint with the user — do not paper over the issue with one of these escape hatches.

## Pattern to prefer: depend on traits, not implementations

When a trait already exists for a concept, accept and return the **trait** in signatures — not the concrete implementation. Concretely: if `UserRepository` is a trait and `PostgresUserRepository` implements it, parameters and return types should be `UserRepository`, never `PostgresUserRepository`. Even when only one implementation exists today, depending on the trait preserves the seam for testing (Mockito mocks the trait) and for later implementations.

**The critical qualifier: only when the trait already exists.** Do not introduce a trait just to satisfy this rule — that is speculative abstraction. If the code today uses a concrete class with no trait above it, continue to use the concrete class. Introducing a trait is a separate decision that belongs in a dedicated refactor and should be scoped accordingly.
