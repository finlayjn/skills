---
name: swift
description: "Swift 6 and SwiftUI rules for app code beyond Apple's Xcode skills and swiftui-pro: strict concurrency under MainActor default isolation, nonisolated types, locks, Observation and models, money and percentages, data states, logging, secrets, formatting, availability, charts, live lists, layout stability, repeating animations, previews, accessibility, navigation, titles and bars, and Xcode tooling. Load whenever writing, editing or reviewing Swift code."
title: "Swift"
category: coding
tags: ["swift", "swiftui", "ios", "concurrency"]
globs: ["**/*.swift"]
metadata:
  date: 2026-11-24
---

# Swift

Written for Swift 6.4 and Xcode 27. This skill builds on two others; load them too:

- **Apple's skills**, exported from Xcode with `xcrun agent skills export`: `swiftui-specialist`,
  `swiftui-whats-new-27`, `modernize-tests` and `xctrace`. Re-export them after each Xcode update.
- **`swiftui-pro`** (`npx skills add twostraws/swiftui-agent-skill -s swiftui-pro`), a SwiftUI
  review checklist.

Where they disagree, Apple's skills win, then this one, then `swiftui-pro`. If any are missing,
say so. Known differences:

- **Soft-deprecated APIs:** follow Apple. In feature work, keep them as they are in the view you're
  editing and offer to migrate afterwards; don't mention them in views you aren't editing. Flag
  them everywhere only when asked for a review. (`swiftui-pro` suggests unrelated modernization
  separately.)
- **`ObservableObject` and Combine:** never, including for debouncers (`swiftui-pro` allows it).
- **One type per file:** a view's nested model may share the view's file (`swiftui-pro` flags it).
- **`toolbarMinimizeBehavior`:** iOS 27 renamed it `toolbarMinimizationBehavior`; Apple's
  `swiftui-whats-new-27` still shows the old name.

When you're unsure whether a rule applies, read the matching reference before writing code:

- `references/concurrency.md`: isolation, `nonisolated`, tasks, locks, cancellation, observation
  outside views, warnings, recent Swift versions.
- `references/code.md`: models, money and percentages, data states, logging, secrets, files and
  formatting, availability, looking up APIs, tests.
- `references/swiftui.md`: charts, live lists, layout stability, repeating animations, reacting
  to changes, controls, design systems, previews, accessibility.
- `references/navigation.md`: split views and stacks, identity, titles, bars and scrolling,
  dated workarounds for platform bugs.
- `references/tooling.md`: building and testing through the Xcode MCP, active scheme changes,
  gates, project format, compiler errors and flags, profiling and memory.

## Rules that always apply

1. **Swift 6 language mode, data races fixed at the source.** No `nonisolated(unsafe)` or
   `@unchecked Sendable` unless there's genuinely no safe alternative, and then say why.
2. **Under MainActor default isolation, mark what runs off the main actor `nonisolated`:** value
   types, models decoded in the background, transforms, and statics such as loggers and caches. A
   plain `Codable` struct is otherwise main-actor-only.
3. **Structured, modern concurrency.** `async`/`await` and child tasks; `@concurrent` for heavy
   work; no GCD unless an API requires a queue; no `Task.detached`; never drop a `Task`'s error.
4. **Money is `Decimal`.** Never `Double`, and never a `Decimal` built from a float literal.
   Format percentages from fractions with a format style.
5. **Keep data states distinct.** `nil` means not available; `""`, `0` and `[]` mean it exists but
   is empty. Use an explicit state enum where loading or failure matters.
6. **Log with `os.Logger`, never `print` in app code.** Mark sensitive numbers `.private`; never
   log secrets.
7. **Secrets stay in the Keychain.** Never `Encodable`, `public`, logged or persisted anywhere else.
8. **Follow the project's design system** (styles, tokens, components) before system defaults,
   and ask before adding to it.
