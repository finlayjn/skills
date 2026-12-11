# Navigation-related UI

## View transitions

- Start a view transition only where `document.startViewTransition` exists and
  `prefers-reduced-motion: reduce` doesn't match. Otherwise apply the update directly.
- A `view-transition-name` must be unique among rendered elements while the transition runs;
  a duplicate skips the whole transition. Set names only on the parts that morph (the source in
  the old view, the target in the new one), only for the duration of the transition, and remove
  them afterwards. Never give every item in a list a static name.

## Scroll positions

- On history navigation, browsers restore only the window's scroll position, and with
  client-side routing even that is up to the router. Inner scrollers (panes, sidebars, lists)
  keep whatever position they had, or start at the top when re-rendered.
- Save each inner scroller's position per history entry and restore it on back and forward,
  after the new content has rendered. Reset it to the top on a new navigation, including one that
  reuses the same page component with different parameters. SvelteKit: a page's `snapshot` export
  stores state per history entry.

## Responsive layout on the server

- For layout that is server-rendered, choose between layouts with CSS media or container
  queries: render both and hide one with CSS. A JavaScript media query has no value on the
  server, so the first paint uses a default layout and phones flash the desktop one before
  hydration.
- Use JavaScript media queries only for behaviour, or for content that appears after an
  interaction.

## Sources

- CSS View Transitions 1: https://drafts.csswg.org/css-view-transitions-1/
- MDN, View Transition API: https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API
- MDN, prefers-reduced-motion: https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion
- HTML, history scroll restoration: https://html.spec.whatwg.org/multipage/nav-history-apis.html#scroll-restoration-mode
- SvelteKit, snapshots: https://svelte.dev/docs/kit/snapshots
