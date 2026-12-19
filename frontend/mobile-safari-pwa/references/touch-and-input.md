# Touch, forms and focus

The full accessibility rules are in the `accessibility` skill. These are the parts iOS triggers.

- Give form controls a `font-size` of 16px or more. Smaller ones make iOS zoom on focus.
- Never prevent that zoom with `maximum-scale=1` or `user-scalable=no`: they block zoom for
  people who need it.
- For an amount typed on an on-page keypad, keep a real `<input>` with `inputmode="none"`: it
  keeps focus, the caret and its semantics, and the system keyboard stays down.
- Gate hover styles with `@media (hover: hover)`, so they don't stick after a tap.
- Use `touch-action: manipulation` on custom controls, so a tap isn't held back for double-tap
  zoom.
- Start pointer capture (`setPointerCapture`) only after the pointer moves past a small threshold,
  so taps still fire `click`.
- A tap focuses the tapped button after the finger lifts, and the tap's `click` can report
  `pointerType` `"mouse"` (Safari 27.2). Judge touch from `pointerdown`, and drive focus-based UI
  such as tooltips only when the element matches `:focus-visible`, or a tap opens it under the
  finger.
- `mask-image` clips the native focus outline. On a masked element, draw your own focus ring
  inside the mask or on an unmasked wrapper.

## Sources

- [CSS-Tricks: 16px text prevents iOS form zoom](https://css-tricks.com/16px-or-larger-text-prevents-ios-form-zoom/)
- [MDN: hover media feature](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/hover)
