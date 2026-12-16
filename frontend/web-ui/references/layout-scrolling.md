# Layout and scrolling

## Scroll containers

- Give every scroll container `position: relative`. It clips an absolutely positioned
  descendant only when it is that descendant's containing block or contains it; otherwise the
  descendant escapes the clip. The same chain decides what IntersectionObserver clips.
- `overflow-x: auto` alone makes the vertical axis scroll too, because `visible` computes to
  `auto` next to a scrolling axis. When only sideways scrolling is meant, use `overflow: auto clip`
  or add `overflow-y: clip` (Tailwind `overflow-y-clip`). Since Chrome 156 the clipped axis is then
  not a scroll container at all; Firefox and Safari treat `clip` as `hidden`, which is the old fix.
- `scroll-padding` applies only to the scroll container it's set on. Padding on `<html>` doesn't
  reach a nested pane: set it on the pane too.
- `position: sticky` inside a padded scroller sticks below the padding, not at the scroller's
  edge, in every engine (the spec text disagrees; CSSWG #3352 is open). To stick flush, move the
  padding onto the content or replace it with a spacer element.
- To detect when a sticky element is stuck without measuring on every scroll, watch its parent
  with an `IntersectionObserver` whose `rootMargin` shrinks the root to a thin band just above the
  sticky line. End the band a fraction of a pixel above the line: boxes that only touch count as
  intersecting, so an element resting exactly on its line would read as stuck.
- Add `scrollbar-gutter: stable` (Baseline 2024) to scrollers whose overflow comes and goes
  (filtered lists, panes), so content doesn't shift sideways when a classic scrollbar appears.

## Sticky table headers

- A sticky `thead` inside a sideways scroller sticks to that scroller, not the page. In Chrome
  156+, a wrapper with `overflow: auto clip` lets it stick to the page while scrolling sideways.
  Detect that with `@supports named-feature(single-axis-scroll-container)`.
- Elsewhere, choose a fallback:
  - a wrapper with a capped height that scrolls both ways, with `thead` sticky inside it, when
    page-level stickiness isn't needed;
  - a separate header outside the scroller that follows it sideways on a `ScrollTimeline`
    (Baseline 2026-10; Firefox ESR 153 lacks it).

## Mirrored scrollers

- Setting `scrollLeft` or `scrollTop` from code stops a momentum scroll on that element (WebKit
  and iOS especially). Sync one way: only the scroller the user is scrolling writes to the other.
- A follower moved by a `ScrollTimeline` needs no writes. `scrollend` (Baseline 2025-12) tells
  you when the user has stopped.

## Scroll chaining and anchoring

- Add `overscroll-behavior: contain` to inner panes, menus, sheets and modal bodies, so reaching
  their end doesn't scroll the page behind them.
- daisyUI projects already lock page scroll while a modal is open (see the `daisyui-rules` skill); don't
  add a second lock. Without daisyUI, `dialog:modal { overscroll-behavior: contain }` plus
  `dialog::backdrop { overflow: hidden; overscroll-behavior: contain }` replaces locking `body`,
  which shifts layout and can break sticky. The backdrop part needs Chrome 144+ or Firefox 150+;
  Safari ignores it.
- Scroll anchoring is on in every engine since Safari 27 (Baseline 2026-09): content inserted
  above the viewport no longer moves what the user is reading. Set `overflow-anchor: none` on
  scrollers whose position you manage yourself: bottom-anchored chat or logs, virtualized lists,
  and code that restores `scrollTop` after a prepend.

## Flex and size containment

- In a flex column capped only by `max-height`, with a scroller that takes the remaining space,
  give the fixed parts (header, input, footer) `flex-shrink: 0` (`shrink-0`). The container's
  height is indefinite, so the fixed parts can shrink to their content height: an input with a
  set height shrinks to its text. The scroller already has an automatic minimum of 0.
- `contain: size` on a sidebar stops its long content stretching a row sized to its content. The
  element lays out as if empty, so it contributes nothing to the row. It needs a height from
  elsewhere (stretch in a grid or flex row, an explicit size, or `contain-intrinsic-size`), or it
  collapses to 0. Give it `overflow: auto` so its content scrolls.

## Sources

- css-overflow-3, single-axis scroll containers: https://drafts.csswg.org/css-overflow-3/#single-axis-scroll-container
- css-position-3, sticky insets: https://drafts.csswg.org/css-position-3/#stickypos-insets
- csswg-drafts #3352: https://github.com/w3c/csswg-drafts/issues/3352
- css-flexbox-1, automatic minimum size: https://drafts.csswg.org/css-flexbox-1/#min-size-auto
- css-contain-2, size containment: https://drafts.csswg.org/css-contain-2/#size-containment
- Chrome 156 release notes: https://chromestatus.com/release-notes/156
- MDN, overscroll-behavior: https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/overscroll-behavior
- Chrome, prevent page scroll under a modal: https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/prevent-page-scroll-under-modal-dialog
- WebKit, Safari 27.0: https://webkit.org/blog/18325/webkit-features-for-safari-27-0/
