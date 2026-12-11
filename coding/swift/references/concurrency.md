# Concurrency

## Isolation

- An app target with `SWIFT_DEFAULT_ACTOR_ISOLATION = MainActor` makes every unannotated
  declaration `@MainActor`, including conformances and statics. Swift packages default to
  `nonisolated` unless they set `.defaultIsolation(MainActor.self)`, so a class in a package that
  holds UI state needs an explicit `@MainActor`. Keep packages for networking, decoding and other
  non-UI code off the main actor by default.
- Under MainActor default isolation, a plain `struct Model: Codable` gets a main-actor-only
  conformance, so decoding it off the main actor doesn't compile. Adding `Sendable` doesn't fix
  this (Swift 6.4.2). Use one of:
  - `nonisolated struct Model: Codable`
  - `struct Model: nonisolated Codable`
  - a `nonisolated extension` holding the conformance or helpers
- Static and global `let`s are main-actor too: an unannotated `extension Logger { static let … }`
  can't be used off the main actor. Mark such statics `nonisolated`.
- Plain `nonisolated` is fully checked. `nonisolated(unsafe)` turns checking off; it isn't a fix.
- `@MainActor` on a class holding UI state is implied under default isolation; writing it anyway
  is harmless.

## Tasks

- Prefer structured concurrency (`async let`, task groups, `.task` on views) to unstructured
  `Task {}`. A `Task {}` owns its errors: handle them inside it. Swift 6.4 warns when a throwing
  `Task {}` drops its error (SE-0520).
- Move CPU-heavy work off the caller's actor by calling a `@concurrent` function (SE-0461), not
  with `Task.detached`, which drops priority, task-locals and actor inheritance.
- Since Swift 6.2, a `nonisolated async` function runs on the caller's actor by default
  (`nonisolated(nonsending)`); mark it `@concurrent` when it must run in the background.
- `Task.immediate` starts synchronously on the current actor until its first suspension; use it
  where ordering with the current work matters.
- Use GCD only where an API requires a queue (AVFoundation delegates, `NWConnection`).
- Use `Task.sleep(for:)`, never `Task.sleep(nanoseconds:)`.

## Cancellation

- Check for cancellation in long loops (`try Task.checkCancellation()`), and let it propagate
  through functions and models rather than swallowing it.
- A cancelled run is no outcome, not a failure. Where a task writes view state (a `.task(id:)`
  load), `guard !Task.isCancelled` after each `await` and write nothing: no error and no stale
  result over the newer run's. Don't match on `CancellationError`: URLSession throws
  `URLError(.cancelled)`. Clear the error on success.
- Cleanup that must finish even when the task is cancelled runs in `defer` (Swift 6.4 allows
  `await` there, SE-0493) or inside a cancellation shield (SE-0504).

## Bridging callbacks

- Wrap a callback API with `withCheckedContinuation` / `withCheckedThrowingContinuation`, resuming
  exactly once on every path. Prefer an existing `async` overload when the API has one.

## Shared mutable state

- First choice: keep it on an actor or the main actor.
- When access must be synchronous, use `Mutex` from the Synchronization framework (SE-0433,
  iOS 18+), stored as a `let` or `static let`; it needs no separate allocation and is always
  `Sendable`. `OSAllocatedUnfairLock` is only for code that must run before iOS 18.
- Use `Atomic` (SE-0410) for counters and flags.

## Observation outside views

- To react to an `@Observable` model outside SwiftUI, iterate `Observations { … }` (SE-0475,
  iOS 26+) instead of Combine.

## Warnings

- Keep warnings at zero. Scope an exception to one declaration with `@diagnose` and a reason
  (SE-0522), never module-wide.
- Consider strict memory safety checking (SE-0458) for crypto and signing code.

## Recent Swift versions

- **6.2:** default isolation (SE-0466), caller-actor `async` and `@concurrent` (SE-0461), isolated
  conformances (SE-0470), `Task.immediate`, `Observations`, `InlineArray` and `Span`, strict
  memory safety (SE-0458).
- **6.3:** `weak let` (SE-0481), module selectors.
- **6.4:** dropped-`Task`-error warning (SE-0520), `await` in `defer` (SE-0493), cancellation
  shields (SE-0504), noncopyable continuations (SE-0528), `~Sendable` (SE-0518), `@diagnose`
  (SE-0522).

## Sources

- Swift Evolution proposals: https://github.com/swiftlang/swift-evolution/tree/main/proposals
- Swift 6.2 approachable concurrency: https://www.swift.org/documentation/articles/swift-6.2-release-notes.html
- Mutex: https://developer.apple.com/documentation/synchronization/mutex
- Apple `swiftui-specialist` skill, `references/dataflow.md` (exported from Xcode 27.2)
