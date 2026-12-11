# Keyboard and focus

- Never use a positive `tabindex`: `0` joins the tab order, `-1` focuses from code only.
- No click handlers on `div`, `span` or `li`. Use a `<button>` or `<a href>`, which bring keys.

## Focus indicator

- Never remove the outline without a replacement at 3:1 against its surroundings. Tailwind 4:
  `outline-hidden` keeps one in forced-colors mode, `outline-none` doesn't.
- Box-shadow rings vanish under `forced-colors: active`; check focus styles there.
- Rows or links that reach a scroller's edge get an inset outline (negative `outline-offset`),
  because the scroller clips an outset one.

## Scrollable regions

- A box that scrolls and may hold no control gets `tabindex="0"`, `role="region"`, a name and a
  visible focus ring. Chrome 130+ and Firefox focus scrollers on their own; Safari doesn't
  (WebKit bug 277290, open in Nov 2026).
- Add this only to boxes that actually scroll: each named region is a landmark.
- Svelte: `a11y_no_noninteractive_tabindex` fires here. Silence it on the element with the
  reason after the code, with no comma straight after it (runes mode reads the rest as prose):
  `<!-- svelte-ignore a11y_no_noninteractive_tabindex Safari doesn't focus scrollers -->`.

## Focus not obscured

- Nothing focused may land under a fixed or sticky bar: give `<html>` `scroll-padding`.
- That doesn't reach nested scrollers. A column that scrolls under a bar needs its own
  `scroll-padding-top`; under a sticky header, pad the scroller or give the header's controls
  `scroll-margin-top`; a pinned column needs `scroll-padding-left`.

## Never drop focus

- A focused element that becomes `disabled` or is removed sends focus to `<body>`. Mark busy
  controls `aria-disabled="true"` and return early in the handler instead.
- A "load more" button stays the same element while it loads. A button that asks for
  confirmation changes in place and says so in a status line.
- When the focused element is removed (a deleted row), move focus to its replacement or the
  nearest logical neighbour.

## After navigation

- On a client-side route change, announce the new page and move focus to its start, as a full
  load would. SvelteKit announces the `<title>` and focuses `<body>` (or an `[autofocus]`
  element); customise in `afterNavigate`.
- When the page's scroller isn't the window, move focus into it (`tabindex="-1"`) so Space and
  Page Down work. Skip hash targets and navigations that keep focus.
- A navigation that only changes the query string keeps focus and scroll. SvelteKit 3:
  `goto(url, { reset: false })`, or `data-sveltekit-reset="false"` on links and GET forms.
  Kit 2's `keepFocus` and `noScroll` throw in Kit 3.
- View transitions don't move focus: move it to where the user is going (the opened view's
  selected tab, or back to the control that opened it).

## Sources

- SC 2.4.7 Focus Visible: https://www.w3.org/WAI/WCAG22/Understanding/focus-visible.html
- SC 2.4.11 Focus Not Obscured: https://www.w3.org/WAI/WCAG22/Understanding/focus-not-obscured-minimum.html
- HTML focus fixup: https://html.spec.whatwg.org/multipage/interaction.html#focus-fixup-rule
- Focusable scrollers: https://github.com/web-platform-tests/interop/issues/762
- Tailwind 4 outline: https://tailwindcss.com/docs/upgrade-guide#renamed-outline-utility
- SvelteKit: https://svelte.dev/docs/kit/accessibility, https://svelte.dev/docs/kit/link-options
