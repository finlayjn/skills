# Viewport, safe areas and the keyboard

## Safe areas

- Add `viewport-fit=cover` to the viewport meta. Without it, `env(safe-area-inset-*)` is 0.
- Pad with `env()` and a fallback: `env(safe-area-inset-bottom, 0px)`.
- On a cold start of an installed app the insets can change once layout settles. Don't cache the
  first value.

## Installed apps misreport the viewport (WebKit bug 301108)

- Since iOS 26, a Home Screen app with `viewport-fit=cover` reports `innerHeight`,
  `visualViewport.height` and `100dvh` short by the top safe-area inset, leaving a dead band.
  Still open on iOS 27.2. Signature: `screen.height - innerHeight` equals the top inset.
- Two workarounds; choose per app:
  - Size full-height layouts with `100lvh` instead of `100dvh` or `innerHeight`. In WebKit
    `100vh` equals `100lvh`.
  - Switch `apple-mobile-web-app-status-bar-style` away from `black-translucent` (for example to
    `default`). Reports tie the dead band to `black-translucent`; the page then no longer draws
    under the status bar.
- Fixed elements can sit off from the layout in the same way. Test the installed app, not only
  the Safari tab.

## Keyboard

- iOS resizes only the visual viewport. The layout viewport and `lvh` units don't change.
- `interactive-widget` isn't in shipping Safari (through 27.2). The VirtualKeyboard API and
  `env(keyboard-inset-*)` are unsupported.
- For keyboard-aware UI, listen to `visualViewport` `resize` and `scroll` events. Read `offsetTop`
  as well as `height`.
- iOS 26.0 didn't reset `visualViewport.offsetTop` after the keyboard closed, which misplaces
  fixed elements. Re-read both after the field blurs.
- Fixed elements stay where they are when the keyboard opens, so a bottom bar ends up behind it.
  To keep one on the keyboard, raise it by `innerHeight − visualViewport.height −
  visualViewport.offsetTop` while its field is focused, and set it back to 0 on blur rather than
  trusting the last reading.
- Drop the bottom safe-area padding while the keyboard is up.
- iOS scrolls the window to reveal a focused field even when the document is scroll-locked, in
  Safari tabs and installed apps. Save `scrollY` before focus and restore it after blur.
- Safari 27 turns scroll anchoring on by default (`overflow-anchor: auto`). It can interact with
  focus scrolling; check focus flows after upgrading.

## Scrolling

- Scroll the page with one native document scroll, not an inner full-height scroller. It keeps
  Safari's own scroll behaviour, and the tint follows the page. Lock scrolling only where needed.
- Use `overscroll-behavior: contain` on sheets and inner scrollers (Safari 16+) instead of
  JavaScript scroll-lock hacks.
- A composited scroller whose top edge isn't on a whole device pixel shows one device-pixel row
  of its content above that edge (WebKit bug 328520). Keep its top on whole pixels, or overlap it
  with an opaque row above: `position: relative; z-index: 1` on the row and `margin-top: -1px` on
  the scroller.
- The fix for bug 328520 merged in WebKit in November 2026 and isn't in Safari 27.2. A similar
  seam beside a sticky first column probably has the same cause.

## Sources

- [MDN: env()](https://developer.mozilla.org/en-US/docs/Web/CSS/env)
- [WebKit bug 301108](https://bugs.webkit.org/show_bug.cgi?id=301108)
- [WebKit bug 328520](https://bugs.webkit.org/show_bug.cgi?id=328520) and [PR #79578](https://github.com/WebKit/WebKit/pull/79578)
- [WebKit: Safari 27.0](https://webkit.org/blog/18325/webkit-features-for-safari-27-0/)
- [Apple Developer Forums 800125: visualViewport.offsetTop](https://developer.apple.com/forums/thread/800125)
- [Red Eye Automation: the iOS web app dead band](https://redeyeautomations.com/notes/ios-pwa-dead-band)
- [Bramus: interactive-widget in WebKit](https://www.bram.us/2026/09/11/webkit-supports-interactive-widget-and-hopefully-safari-will-too/)
- [MDN BCD: VirtualKeyboard](https://github.com/mdn/browser-compat-data/blob/main/api/VirtualKeyboard.json)
- [MDN: overscroll-behavior](https://developer.mozilla.org/en-US/docs/Web/CSS/overscroll-behavior)
- [codegenes: iOS scroll on keyboard open](https://www.codegenes.net/blog/safari-on-ios-scrolls-beyond-html-element-when-virtual-keyboard-is-opened/)
