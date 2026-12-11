# Infinite scroll and long feeds

## The observer

- Observe the sentinel with `root` set to the real scroll container when the list scrolls inside
  a pane. With the viewport as root, `rootMargin` grows only the viewport, so a preload margin
  never reaches inside the pane: the sentinel fires only once it's visible in the pane.
- To preload, use `root: scroller` with `rootMargin`, or keep the viewport root and set
  `scrollMargin` (Chrome 120+, Firefox 141+, Safari 26+), which grows each nested scroller's clip.
- Keep the sentinel's containing block inside the scroller (a positioned scroller, see
  `layout-scrolling.md`). An absolute sentinel that escapes the pane's clip looks visible all the
  time.

## Loading

- Load once per intersection: start a load when the sentinel goes from not intersecting to
  intersecting, and re-arm only when it leaves.
- After a load, continue while the sentinel still intersects only if `scrollHeight` grew;
  otherwise wait for it to leave and return.
- Never gate loading on a flag that can stay true, such as a `loading` flag not cleared on error:
  the list silently stops for good.
- Don't unobserve and re-observe the sentinel to retrigger a load. `observe()` always delivers an
  initial entry, so a sentinel that is still visible fires again and the loads loop.
- A layout that grows the scroller asynchronously (placement in `requestAnimationFrame`, images
  without reserved size, JavaScript masonry) leaves the sentinel intersecting after each load, so
  loads run away. Measure `scrollHeight` only after that layout has settled, and reserve image
  sizes up front.

## Masonry

- CSS `columns` rebalances every item when you append, so existing cards move to other columns.
  For an appending feed, place items into fixed columns yourself (each new item to the shortest
  column) or use a grid.
- Native masonry, `display: grid-lanes`, ships only in Safari 26.4+ and is behind flags in Chrome
  and Firefox. Firefox 159 removed the old `masonry` grid syntax. Use it only inside
  `@supports (display: grid-lanes)`.

## Long feeds

- Skip rendering off-screen items with `content-visibility: auto` and
  `contain-intrinsic-size: auto <estimate>` (Baseline 2025-09). The `auto` keyword remembers each
  item's real size once rendered, so the scrollbar doesn't jump back.
- Don't read layout (sizes, offsets) of skipped items: it forces them to render.
- Feeds that prepend or keep the newest item at the bottom set `overflow-anchor: none` when they
  manage the scroll position themselves (see `layout-scrolling.md`).

## Sources

- IntersectionObserver, observe(): https://w3c.github.io/IntersectionObserver/#observe-target-element
- IntersectionObserver, scrollMargin: https://w3c.github.io/IntersectionObserver/#dom-intersectionobserverinit-scrollmargin
- MDN, IntersectionObserver.scrollMargin: https://developer.mozilla.org/en-US/docs/Web/API/IntersectionObserver/scrollMargin
- Firefox 159 release notes: https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Releases/159
- web.dev, content-visibility: https://web.dev/articles/content-visibility
