# Code

## Models

- A view with logic worth testing (loading, validation, transforms, async work) gets an
  `@Observable` model, owned with `@State private var`. Simple local UI state (toggles, text)
  stays in `@State`. Display-only views take plain values.
- Apple's `swiftui-specialist` covers the rest of a model's data flow (`Equatable` property types,
  `private` `@State`, observation granularity).

## Money and percentages

- Money is `Decimal`, never `Double`.
- Never build a `Decimal` from a float literal or a `Double`: `let d: Decimal = 3.133` becomes
  `3.132999999999999488`. Use `Decimal(string:)`, integer minor units, or decode it
  (`JSONDecoder` decodes `3.133` exactly).
- Format percentages with `.percent` from a fraction, never by multiplying by 100. For `Double` and
  `Decimal`, `.percent` reads `0.25` as 25%; for `Int`, it reads `25` as 25%.
- Format currencies with `.currency(code:)`.

## Data states

- `nil` means not available; `""`, `0` and `[]` mean the value exists but is empty.
- Where loading, failure and empty need different UI, use an explicit enum
  (`.loading`, `.failed(Error)`, `.loaded(Value)`) rather than an optional.

## Logging

- Use `os.Logger` with one category per functional area and the right level: `.debug` for
  development detail, `.info` for lifecycle and state changes, `.error` for failures.
- `Logger` redacts interpolated strings and objects by default but shows numbers and Booleans.
  Mark sensitive numbers (balances, amounts) `.private` explicitly; never log secrets at all.
- `print` is fine in scripts, command-line tools and playgrounds, not in app code.

## Secrets

- Tokens and keys are never `Encodable`, `public`, logged or stored outside the Keychain
  (never `UserDefaults` or `@AppStorage`). Decoding a token from a response is fine.
- Store Keychain items with the most restrictive `…ThisDeviceOnly` accessibility that works, and
  keep private keys in the Secure Enclave where possible.

## Files and formatting

- One top-level type per file, named after it; a view's nested model may share the view's file.
- Format with Apple's swift-format (`xcrun swift-format`, shipped with Xcode). Commit a full
  `.swift-format` generated with `dump-configuration` that lists every rule, since rules left out
  fall back to defaults that change between Xcode versions. Lint with
  `xcrun swift-format lint --strict --recursive --parallel`; some rules run only in `lint`.
- For naming and anything the formatter doesn't decide, follow the Swift API Design Guidelines.
- Avoid force unwraps and force `try` unless failure is truly unrecoverable.

## Availability

- Don't add `#available` checks for versions at or below the deployment target. Swift 6.4's
  `anyAppleOS` availability covers OS 26 and later.

## Looking things up

- Don't guess Apple APIs. Look them up with the Xcode MCP's `DocumentationSearch`, and ask when
  unsure about the newest OS.

## Tests

- New unit tests use Swift Testing (`@Test`, `#expect`, `try #require` instead of force unwraps,
  parameterized tests); see Apple's `modernize-tests` skill. UI tests stay on XCTest until the
  project moves to Xcode 27.3, which lets them use Swift Testing.

## Sources

- Swift API Design Guidelines: https://www.swift.org/documentation/api-design-guidelines/
- swift-format: https://github.com/swiftlang/swift-format
- Decimal percent format style: https://developer.apple.com/documentation/foundation/decimal/formatstyle/percent
- Logger privacy: https://developer.apple.com/documentation/os/logger
- Keychain accessibility: https://developer.apple.com/documentation/security/keychain-items
- Swift Testing: https://developer.apple.com/documentation/testing
