# Toolbar tint

Since iOS 26, Safari tints its toolbars and the status-bar area from the page, in browser tabs
and installed apps. Apple doesn't document how. These rules come from WebKit's source
(`LocalFrameView::fixedContainerEdges` and `PageColorSampler`, read November 2026) and device
tests. Its constants changed between iOS 26 builds, and shipping Safari can lag the source. Current
for iOS / Safari 27.2; re-check on a device after each iOS update.

## What Safari samples

- For each edge, Safari hit-tests one point: about 4px in from the edge, at the edge's midpoint.
  The topmost element there counts.
- From that element it walks up to the first `fixed` or `sticky` ancestor. A sticky element
  counts whether or not it is stuck.
- Anything drawn at that point counts, including a child that overflows a narrower fixed parent.
- The first hit-test ignores `pointer-events`. If it lands on an invisible
  `pointer-events: none` container, Safari hit-tests again honouring `pointer-events`.
- Assume a fixed or sticky element 80% or wider, at the edge, will tint the toolbar. WebKit's
  source skips elements under 90% of the edge length; device tests found about 80%.
- An element longer than 105% of the viewport along the adjacent side is skipped.
- Excluded: `visibility: hidden`, opacity below 0.1, a box with no background, no backdrop filter
  and no children, and a full-viewport container with a negative `z-index`.
- Only `fixed` and `sticky` count. An absolutely positioned fill at the top scrolls away and
  never tints.
- With no candidate, Safari tints from the root background colour.

## Colour

- `backdrop-filter` anywhere between the hit point and the fixed container gives no single
  colour, so the toolbar isn't tinted solid. A bar that reaches an edge must not use it, on itself
  or on the child at the edge midpoint. Give it an opaque background, and keep blur for desktop or
  for panes away from the edge.
- Translucency alone doesn't prevent a solid tint. A background alpha of 0.75 or more counts as
  opaque. Lower alpha is blended over the page background.
- A box 10px thick or less isn't read from its CSS colour. Safari samples a 2px strip of pixels.

## Latching

- Safari keeps the previous edge colour for dimming layers (translucent and childless),
  viewport-sized containers (90 to 105% on both axes) and narrow full-height "sidebars". It also
  keeps it when the same container has to be pixel-sampled.
- A colour sampled once can therefore stick after the element moves or changes.
- Don't rest a full-width sticky element near the bottom edge: it tints even when not stuck, and
  the tint latches.
- Fade or scale fixed elements in and out; never animate them toward an edge. Sampling runs on
  layout and scroll updates, so passing through the edge zone can latch a colour (seen on
  devices, not documented).

## Overlays

- A permanent full-screen fixed overlay with a background or children (toast host, click-catcher)
  is viewport-sized and freezes the tint. A completely empty transparent box is skipped.
- Hide a full-screen fixed overlay by unmounting it or with `display: none`. Sources conflict on
  `opacity: 0` and `visibility: hidden`: WebKit's source excludes them, but tests on Safari 26
  show them still tinting.
- Put a modal's dim on the `<dialog>` `::backdrop`. WebKit treats it as a dimming layer blended
  over the page background.
- Safari 26.2 extends `::backdrop` under the toolbars in more cases (WebKit bug 300965); some cases
  are still open (bug 303167).
- If an overlay library dims the page by changing the root background, don't set the root
  background inline: it overrides the dim.

## Root background and `theme-color`

- Set an explicit `background-color` on `html` or `body`, and `color-scheme`. A transparent root
  tints white, or black in dark mode.
- Only the root background colour is used. Background images and video aren't sampled, and a root
  `background-image` repeats over the whole canvas.
- A theme switched at runtime may not retint until reload (WebKit bug 331261).
- iOS 26+ ignores `<meta name="theme-color">` for tinting. Sources disagree on whether installed
  apps still use it. Keep it, and manifest `theme_color`, for Android, Chromium and older Safari.

## iOS 27 status-bar blur

- iOS 27 blurs the top of a Home Screen app, further down than the status bar. In a Safari tab
  the blur is about status-bar height.
- `apple-mobile-web-app-status-bar-style` (`default`, `black` or `black-translucent`) doesn't
  remove it.
- The only known removal is an opaque fixed element at the top, at least 6px tall, within 4px of
  the top edge and 80% or wider. It gives a solid status bar, not a transparent one.
- The status-bar style is captured at install. Delete and re-add the icon to see a change.

## Glass effects

- `prefers-reduced-transparency` works in Chrome 118+ and in Firefox 113+ only behind a pref.
  Safari doesn't support it (WebKit bug 175497).
- Safari accepts `backdrop-filter: url(#filter)`, so `@supports` passes, but doesn't render SVG
  filters such as `feDisplacementMap` there (WebKit bug 245510). Expect blur only. `filter: url()`
  on your own content does render.
- If a `backdrop-filter` pane shows stale paint, promoting it to its own layer
  (`transform: translateZ(0)`) is a known workaround, not a documented fix.

## Sources

- [WebKit LocalFrameView.cpp](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/page/LocalFrameView.cpp)
- [WebKit PageColorSampler.cpp](https://github.com/WebKit/WebKit/blob/main/Source/WebCore/page/PageColorSampler.cpp)
- [WebKit bug 301756, comment 2](https://bugs.webkit.org/show_bug.cgi?id=301756#c2)
- [WebKit bug 300965](https://bugs.webkit.org/show_bug.cgi?id=300965)
- [WebKit bug 245510](https://bugs.webkit.org/show_bug.cgi?id=245510)
- [caniuse: meta theme-color](https://caniuse.com/meta-theme-color)
- [MDN browser-compat-data](https://github.com/mdn/browser-compat-data)
- [Modern Web Weekly #80: the iOS 27 blur](https://modernwebweekly.substack.com/p/so-whats-up-with-the-ios27-blur)
- [1ar.io: Safari 26 Liquid Glass](https://1ar.io/updates/safari-26-liquid-glass-web/)
- [andesco/safari-color-tinting](https://github.com/andesco/safari-color-tinting)
- [kube.io: liquid glass in CSS and SVG](https://kube.io/blog/liquid-glass-css-svg/)
