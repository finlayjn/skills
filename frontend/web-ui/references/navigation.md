# Navigation-related UI

## View transitions

Starting, naming, snapshots and motion: see `view-transitions.md`.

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

- HTML, history scroll restoration: https://html.spec.whatwg.org/multipage/nav-history-apis.html#scroll-restoration-mode
- SvelteKit, snapshots: https://svelte.dev/docs/kit/snapshots
