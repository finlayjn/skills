# View transitions

## Starting one

- Start a view transition only where `document.startViewTransition` exists and
  `prefers-reduced-motion: reduce` doesn't match. Otherwise apply the update directly.
- Choose the transition as it starts, from the layout in use. A JavaScript media query is fine
  here, since it decides behaviour, not the first paint. Phones and desktops usually need
  different motion.
- Give feedback before a slow transition. The update waits for the new view's data, so show a
  spinner on the control that was pressed, and ignore repeat presses until the new view arrives.
  Show a progress bar too, after a short delay (about 150 ms), so it doesn't flash on fast
  changes.

## Names

- A `view-transition-name` must be unique among rendered elements while the transition runs;
  a duplicate skips the whole transition. Set names only on the parts that morph (the source in
  the old view, the target in the new one), only for the duration of the transition, and remove
  them afterwards. Never give every item in a list a static name.
- The same name on both sides morphs one into the other. To make one element leave while
  another arrives (a slide), give the two sides different names (`main-out`, `main-in`).
- Everything unnamed is part of the root snapshot, which sits under every named group. Name
  fixed chrome such as a top bar so sliding content passes beneath it. Set the stacking order
  with `z-index` on `::view-transition-group(name)`.
- Put a class on the document root for the transition's duration, so CSS written for one kind
  of transition doesn't apply to another.

## Snapshots

- Keep the regions you animate mounted across the change, under a layout that persists.
  Morphing between two separately rendered views animates two pictures, and the real view
  jumps into place at the end wherever it doesn't match them exactly.
- A snapshot is a flat picture of the element alone: what shows through a transparent element
  isn't in it. Give regions that move an opaque background while the transition runs, at least
  the window's height (`min-height: 100dvh`): a page shorter than the window, sliding in over
  another, shows the one under it below its foot. Give a morphing group a background wherever
  its picture is narrower than the group.
- By default the old and new pictures stretch to the group's width and scale with it, which
  distorts text when the box changes shape. For anything whose box changes size (a panel that
  grows, a title whose box widens), show the pictures at their natural size, anchored top left
  (`inset: 0 auto auto 0; width: auto; height: auto` on `::view-transition-old()` and
  `::view-transition-new()`), and clip the group (`overflow: clip`).
- Fix the size of anything on the new side that would change size during the transition (a
  page whose content is still loading, a page that gains a scrollbar): give it a fixed height
  and clip its overflow while the transition runs, and reserve the scrollbar's room
  (`scrollbar-gutter: stable`). Some browsers keep the new picture at the size it was captured
  at and squeeze the live content into it (Firefox 160).
- Values that size the new side must be current at capture. A custom property published from a
  `ResizeObserver` (a header's height) can still hold the old view's value, since some browsers
  capture before observers run: measure and set it synchronously in the update callback.
- The new side is live and keeps rendering during the transition. Hold back changes that would
  move its layout mid-transition (a list that loads, an image that decodes) until
  `transition.finished`.

## Motion

- Slide the root's pictures rather than naming something many screens tall (a whole page): a
  named element's picture is one texture of its full height, while the root's are a screen
  each. Keep an arriving page to one screen while the transition runs.
- Where a box changes size, animate its pictures' `transform` (translate and scale between the
  two boxes, measured as each side is named and passed in custom properties) rather than the
  group's width and height, which WebKit animates on the main thread (Safari 27.2).
- A picture that moves inside a group that clips (`overflow: clip`) shows only within the
  group's box, which stays where the element ends up: a column sliding in appears from that
  box's edge, not the window's. Slide the group instead, with `translate`, so it keeps the
  `transform` the browser places it with.
- Move the content inside a morphing region along with it. When a header grows or shrinks, the
  content below it would jump to its new place at the end. Measure the difference as the
  transition starts and pass it in a custom property that the content's keyframes animate from.
- Dividers belong to what moves. During the transition, draw the rule on the moving element and
  hide the static one, so it travels with the element and lands exactly on the static rule.

## Glass

- A backdrop filter sees nothing past an ancestor with opacity below 1 (a backdrop root), so a
  glass pane turns clear while a parent fades, in any animation. Fade the glass element itself,
  and scale or move the parent.
- A picture of glass is clear: it's taken of the element alone, with nothing behind it to blur.
  Draw the blur on the transition's own pseudo-elements: `backdrop-filter` on
  `::view-transition-group()` (with the pane's border, radius and tint, and its pictures
  hidden) for a pane whose contents don't matter, or on `::view-transition-old()` and
  `::view-transition-new()` for one whose contents show. Target several at once with
  `view-transition-class`. Safari 27.2 supports both.
- Safari rebuilds a pane's blur a frame after the transition ends, so it blinks clear. Hold the
  real panes on a solid fill (a class on the root) until two animation frames after
  `transition.finished`.

## Sources

- Filter Effects 2, backdrop root: https://drafts.fxtf.org/filter-effects-2/#BackdropRoot

- CSS View Transitions 1: https://drafts.csswg.org/css-view-transitions-1/
- MDN, View Transition API: https://developer.mozilla.org/en-US/docs/Web/API/View_Transition_API
- MDN, prefers-reduced-motion: https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion
