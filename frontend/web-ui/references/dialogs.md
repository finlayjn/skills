# Dialogs

Native `<dialog>` opened with `showModal()`. Focus and announcement rules are in the
`accessibility` skill; daisyUI's `.modal` is covered by the `daisyui-rules` skill.

## Dismissal

- Route every dismissal through `cancel` and `close`. Cancel buttons call `requestClose()`
  (Baseline 2025-05) or use `command="request-close"` with `commandfor` (Baseline 2025-12), so a
  guard in `cancel` runs for Esc, the back gesture and buttons alike.
- Sync your framework's `open` state from the `close` event, not from your own close calls. The
  browser can close the dialog itself: a second Esc, or `closedby`.
- `closedby="any"` gives light dismiss in Chrome 134+, Firefox 141+ and Safari 27.3+. Until older
  Safari is gone, keep your own backdrop-click close: close only when the press and the release
  both land outside the dialog's box, checked by coordinates, so a drag that ends outside
  doesn't close it.

## Busy dialogs

- Prefer letting the user close a dialog while its request runs. The request continues; the
  `accessibility` skill covers how to report its result.
- Block dismissal only when closing mid-request would be wrong. While busy:
  - set `closedby="none"` (Chrome 134+, Firefox 141+, Safari 27.3+);
  - call `preventDefault()` on `cancel` as well, for Safari before 27.3;
  - disable your own backdrop and close-button handlers.
- `preventDefault()` on `cancel` alone isn't enough. Close watchers (Chrome 120+, Firefox 149+,
  Safari 27.3+) let a second Esc or Android back, with no interaction in between, close the
  dialog anyway. `closedby="none"` prevents that.
- Detect `closedby` support by behaviour, never with `'closedBy' in dialog`: Safari exposes the
  property before it honours it. Setting both it and the `cancel` handler needs no detection.

## Animations and teardown

- Reset or unmount a dialog's content after it has closed and its exit animations have
  settled, not as it closes. A closing dialog stays visible while its exit transition runs.

  ```js
  dialog.close(); // or the same steps inside the `close` handler
  await Promise.allSettled(
    dialog.getAnimations({ subtree: true }).map((a) => a.finished),
  );
  if (!dialog.open) resetContent(); // it may have been reopened mid-exit
  ```

- `getAnimations()` flushes style, so it returns the exit transitions `close()` just started,
  `::backdrop` included. Use `allSettled`: a cancelled animation rejects `finished`.
- Firefox can't transition `display`, so a plain `<dialog>` hides instantly there and the list is
  empty. Accept that. `overlay` is Chromium-only, so in Firefox and Safari the dialog and its
  backdrop leave the top layer at once.
- Entry uses `@starting-style`. On the closed state, list `display` and `overlay` in
  `transition-property` and set `transition-behavior: allow-discrete` as its own declaration:
  older parsers drop a whole `transition` shorthand that contains it.
- Animate `::backdrop` alongside the dialog. Shorten or drop motion under
  `prefers-reduced-motion: reduce`.

## Elements above a modal

- While a modal dialog is open, every node outside it is inert. That includes elements portaled
  to `<body>` and popovers stacked above it in the top layer, so making a third-party menu, date
  picker or toast a popover doesn't help.
- Render or portal such elements inside the open dialog first; most libraries take a container
  or target option. Fall back to a class-driven modal (not `showModal()`) only when that's
  impossible.
- Moving an open dialog or popover with `appendChild` closes it. `moveBefore()` keeps it open
  (Chrome 133+, Firefox 144+, not Safari).

## Sources

- HTML, modal dialogs, inert subtrees and close watchers: https://html.spec.whatwg.org/multipage/interaction.html
- MDN, dialog: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog
- Chrome, dialog guide: https://developer.chrome.com/docs/modern-web-guidance/guides/ui-components/dialog
- Chrome, animate to and from the top layer: https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/animate-to-from-top-layer
- Chrome, persistent top layer UI: https://developer.chrome.com/docs/modern-web-guidance/guides/ui-behaviors/persistent-top-layer-ui
- web-features, dialog closedby: https://web-platform-dx.github.io/web-features-explorer/features/dialog-closedby/
