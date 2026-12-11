# Semantics

## Page structure

- Give every page a unique, descriptive `<title>`. Routers that announce client-side
  navigations (SvelteKit does) read it, so duplicate titles make navigations sound alike.
- Set `<html lang>` to the page's language. SvelteKit ships `lang="en"`; for other languages
  use `lang="%lang%"` in `app.html`, filled in the `handle` hook.
- Use one `<main>`. Name each landmark of a kind that appears more than once (two `<nav>`s).
- Add a skip link to the main content as the first focusable element. SvelteKit adds none.
- Keep headings in order. A page with no visible title gets an `sr-only` `<h1>`.

## Names and ARIA

- Informative images have `alt` text; decorative ones `alt=""`.
- Icon-only buttons and links get `sr-only` text or `aria-label`, never `title` alone, which
  touch and keyboard users never see.
- A name contains the visible label, ideally at the start ("Delete Jane Doe", not "Jane Doe:
  remove"), so voice users can say what they see. Prefer visible plus `sr-only` text, or
  `aria-labelledby`, to an `aria-label` that can drift from the visible text.
- Put `aria-label` only on elements with a role. A plain `div` or `span` is `generic`, which
  can't be named: name a landmark instead, or use `sr-only` text.
- Use only valid roles, attributes and tokens, and no redundant roles.
- `aria-current="page"` goes only on the link to the current page; `"true"` marks an item
  current in another sense.
- Hide a visual duplicate (a cloned sticky header) with `inert`, not `aria-hidden` plus
  `tabindex="-1"`: `tabindex` doesn't reach focusable descendants, and focusable content inside
  `aria-hidden` is a failure. `inert` is Baseline.

## Meaning beyond colour and graphics

- Pair colour, arrows and icons with words (`sr-only` "Up" or "Down" if not shown).
- Give an informative chart an `sr-only` list or table of the values that matter, and mark the
  SVG's text labels `aria-hidden` so they aren't read twice.

## Tables

- Mark one column as the row header (`<th scope="row">`), so rows are announced by name.
- A column with no visible heading (actions) gets `sr-only` header text; an empty `<th>` fails.
- Name row buttons by their row ("Delete Jane Doe"): visible "Delete" plus `sr-only` text, or
  `aria-labelledby` pointing at the button and the row header.
- To hide a header row, hide its text with `sr-only`. `display: none` or `hidden` on the
  `<thead>` removes it from the accessibility tree.

## Sources

- SC 2.5.3 Label in Name: https://www.w3.org/WAI/WCAG22/Understanding/label-in-name.html
- SC 1.4.1 Use of Color: https://www.w3.org/WAI/WCAG22/Understanding/use-of-color.html
- H63 row headers: https://www.w3.org/WAI/WCAG22/Techniques/html/H63
- WAI-ARIA 1.2 `generic`: https://www.w3.org/TR/wai-aria-1.2/#generic
- APG landmarks: https://www.w3.org/WAI/ARIA/apg/practices/landmark-regions/
- MDN `inert`: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Global_attributes/inert
