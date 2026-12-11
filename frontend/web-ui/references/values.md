# Displaying values

## Data states

- Keep loading, reloading (stale data on screen), missing, error and zero distinct from the
  fetch to the display. How each looks is the project's choice; never turn one into another.
- Model them in the data, not just the markup: `null` for missing, a separate error, a separate
  in-flight flag. Never `value ?? 0`, and never an empty string for a value you don't have.
- A reload keeps the stale value visible; it doesn't blank it or fall back to loading. A failed
  fetch is an error, not an empty list or a zero.

## Numbers and units

- Numbers compared in columns, or that update in place, use tabular figures:
  `font-variant-numeric: tabular-nums` (Tailwind `tabular-nums`). The font must have a `tnum`
  feature.
- Right-align compared numbers and give a column one number of fraction digits (set
  `minimumFractionDigits` and `maximumFractionDigits` to the same value).
- A value never wraps away from its sign or unit. Put `white-space: nowrap` on the value. When
  you join a value and a unit yourself, use U+00A0 (or U+202F for a narrow space); `Intl` output
  already does.

## Formatters

- Create one shared `Intl` formatter per kind of value (price, percentage, count, date, relative
  time) in one module, and reuse the instances. `toLocaleString` looks up locale data on every
  call; a formatter instance can cache it.
- Wherever the server renders a value, pass an explicit `locale` and `timeZone` to the shared
  formatter. Runtime defaults differ between server (often UTC) and browser, which causes
  hydration mismatches or flashes. Take them from the user's settings or a cookie the client sets,
  or render user-local times only after hydration.
- Relative times ("3 minutes ago") drift between server render and hydration; render them on the
  client.
- Use `Intl` options instead of formatting by hand:
  - `Intl.NumberFormat` (all options below in every engine since 2023): `signDisplay: 'exceptZero'`
    for deltas, `currencySign: 'accounting'` where wanted, `notation: 'compact'` for large counts,
    `trailingZeroDisplay: 'stripIfInteger'`, an explicit `roundingMode`, `formatRange` for ranges,
    and `formatToParts` to style the sign or currency without re-parsing the string.
  - `Intl.RelativeTimeFormat` with `numeric: 'auto'` for "yesterday".
  - `Intl.DurationFormat` (Baseline 2025-03) for durations.
- Temporal isn't Baseline: Chrome 144+ and Firefox 139+, Safari only from 27.3. Polyfill it or
  wait.

## Tests

- Never compare formatted strings to literals. They contain U+00A0, U+202F and bidi marks, and the
  output changes with the engine's ICU and CLDR versions. Compare against the same formatter's
  output, inspect `formatToParts`, or test the values passed to the formatter.

## Sources

- MDN, font-variant-numeric: https://developer.mozilla.org/en-US/docs/Web/CSS/font-variant-numeric
- Matt Ström-Awn, design better data tables: https://mattstromawn.com/writing/tables/
- UAX #14, line breaking: https://www.unicode.org/reports/tr14/
- MDN, Number.toLocaleString: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toLocaleString
- MDN, Intl.NumberFormat(): https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat/NumberFormat
- next-intl, reliable date formatting: https://next-intl.dev/blog/date-formatting-nextjs
- TanStack Start, hydration errors: https://tanstack.com/start/latest/docs/framework/solid/guide/hydration-errors
