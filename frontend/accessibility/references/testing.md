# Testing

## What Svelte and SvelteKit cover

Checked against Svelte 5.57 and SvelteKit 3.4.

- The compiler warns about missing `alt`, `lang`, `href` and iframe `title`; nameless
  icon-only buttons and links; unknown or invalid ARIA and redundant roles; positive
  `tabindex`; click handlers on non-interactive elements.
- It misses `aria-label` on a `div`, `title`-only buttons, unlabelled inputs, empty `<th>`,
  incomplete tab ARIA, contrast, target size, focus and live regions.
- It skips elements with spread attributes (`{...rest}`), `inert` elements and components, so
  wrapper components in a UI kit escape it.
- SvelteKit announces the `<title>` and resets focus after client navigation, and ships
  `<html lang="en">`. It adds no skip link.

## Beyond the compiler

- Run axe in CI (`@axe-core/playwright` or Vitest browser mode) on real pages in each theme.
  Automated tools find about 57% of issues by volume (Deque).
- Keyboard pass: Tab and Shift+Tab, Esc out of every overlay, arrows in widgets. Focus stays
  visible, unobscured and never drops to `<body>`.
- Zoom pass at 320px wide and 200% text; forced-colors pass for focus rings and edges.
- Screen reader smoke test: VoiceOver with Safari, NVDA with Firefox or Chrome.

## Sources

- Svelte compiler warnings: https://svelte.dev/docs/svelte/compiler-warnings
- axe-core: https://github.com/dequelabs/axe-core
- Deque coverage study: https://www.deque.com/automated-accessibility-testing-coverage/
