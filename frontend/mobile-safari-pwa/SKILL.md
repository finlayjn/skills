---
name: mobile-safari-pwa
description: "How web apps behave in iOS Safari and as installed Home Screen web apps: toolbar tinting from fixed and sticky elements, safe areas, viewport units and the keyboard, the iOS 27 status-bar blur, install, manifest, storage, service worker limits, Web Push and standalone navigation. Load when building or reviewing layout, fixed or sticky bars, overlays, forms, the viewport meta, the web app manifest or the service worker of a site used on iPhone or iPad."
title: "Mobile Safari and installed web apps"
category: frontend
tags: ["ios", "safari", "webkit", "pwa", "mobile"]
globs: ["**/*.webmanifest", "**/manifest.json", "**/service-worker.*", "**/sw.*", "**/app.html", "**/index.html"]
metadata:
  date: 2026-11-24
---

# Mobile Safari and installed web apps

Facts here are current for iOS / Safari 27.2 (November 2026). Toolbar tinting is not documented by
Apple: its rules come from WebKit's source and device tests, they changed between iOS builds, and
shipping Safari can lag WebKit's source. Re-check tinting on a device after each iOS update.

Accessibility rules live in the `accessibility` skill and native dialog mechanics in the `web-ui`
skill. This skill repeats only what iOS triggers.

When you're unsure whether a rule applies, read the matching reference before writing code:

- `references/toolbar-tint.md`: how Safari picks the toolbar colour, overlays, the root
  background, `theme-color`, the iOS 27 status-bar blur, glass effects.
- `references/viewport-and-keyboard.md`: safe areas, viewport units in installed apps, the
  keyboard, scrolling, the scroller seam.
- `references/installed-apps.md`: install, manifest, storage, service worker, Web Push, badges,
  standalone navigation, secure-context APIs.
- `references/touch-and-input.md`: form zoom, hover, taps, pointer capture, focus rings.

## Rules that always apply

1. **Wide fixed or sticky elements at an edge tint the toolbar.** Assume a fixed or sticky
   element 80% or wider, at the edge, will tint the toolbar. Keep elements that shouldn't tint
   narrower than that, or more than about 4px from the edge.
2. **No `backdrop-filter` on a bar that reaches an edge.** It leaves Safari no single colour to
   tint with. Give the bar an opaque background; translucent colour alone still tints.
3. **Hide full-screen fixed overlays by unmounting them or with `display: none`.** A mounted
   overlay with a background or children freezes the toolbar colour.
4. **Set an explicit root `background-color` and `color-scheme`.** Safari tints from them when no
   edge element applies. iOS 26+ ignores `theme-color` for tinting; keep it for Android and older
   Safari.
5. **Use `viewport-fit=cover` and pad with `env(safe-area-inset-*, 0px)`.** Without
   `viewport-fit=cover` the insets are 0.
6. **Don't size an installed app from `100dvh`, `innerHeight` or `visualViewport.height` alone.**
   They come up short on iOS 26+ (WebKit bug 301108). Use `100lvh`, or a status-bar style other
   than `black-translucent`.
7. **Form fields use a `font-size` of 16px or more, and zoom is never blocked.** Smaller fields
   make iOS zoom on focus; `maximum-scale=1` and `user-scalable=no` are not the fix.
8. **Feature-detect installed-only APIs and assume nothing runs in the background.** Web Push,
   `Notification` and badges exist only in a Home Screen app, and iOS has no background sync.
