---
name: web-ui
description: "Framework-agnostic browser behaviour for building app UIs: native <dialog> opening, dismissal and teardown, layout and scroll containers, sticky elements, infinite scroll and long feeds, navigation-related UI (view transitions, inner scroll positions, server-rendered responsive layout) and displaying values (data states, number and date formatting). Load whenever building or reviewing dialogs, scrolling panes, lists, tables or formatted values in any web framework."
title: "Web UI"
category: frontend
tags: ["html", "css", "dialog", "scrolling", "infinite-scroll", "intl", "layout"]
globs: ["**/*.svelte", "**/*.tsx", "**/*.jsx", "**/*.vue", "**/*.html", "**/*.css"]
metadata:
  date: 2026-12-17
---

# Web UI

Browser behaviour that every app UI runs into, whatever the framework. Browser support is
stated as of Chrome 158, Firefox 160 (ESR 153) and Safari 27.2. Accessibility specifics are in
the `accessibility` skill; Tailwind variants and daisyUI components are in the `daisyui-rules` skill.

When you're unsure whether a rule applies, read the matching reference before writing code:

- `references/dialogs.md`: opening, dismissing, busy dialogs, animations, teardown, elements
  that must sit above a modal.
- `references/layout-scrolling.md`: scroll containers, sticky elements, flex and size
  containment, mirrored scrollers, scroll chaining and anchoring.
- `references/infinite-scroll.md`: sentinels and observers, runaway loads, masonry, long feeds.
- `references/navigation.md`: inner scroll positions, history kept by the app, server-rendered
  responsive layout.
- `references/view-transitions.md`: starting one, names, snapshots that don't jump, stretch
  or show through, motion that stays smooth on phones, and glass panes in a transition.
- `references/values.md`: data states, numbers, units, `Intl` formatters, dates on the server,
  tests.

## Rules that always apply

1. **Tear a dialog down after it has closed.** Close it, await its exit animations with
   `Promise.allSettled`, then reset content only if `!dialog.open`.
2. **The `close` event is the truth.** Dismiss through `requestClose()` so `cancel` guards run,
   and sync framework state from `close`, because the browser can close a dialog itself.
3. **Anything above a modal renders inside it.** Everything outside an open modal dialog is
   inert, popovers included. A class-driven modal is the fallback, not the default.
4. **Sideways-only scrollers clip the other axis.** Use `overflow: auto clip` (or
   `overflow-y: clip`), and make every scroller `position: relative` so it clips what it holds.
5. **Infinite scroll loads once per intersection.** Re-arm when the sentinel leaves, continue
   only when `scrollHeight` grew, never re-observe a visible sentinel, and observe against the
   real scroll container.
6. **Keep data states distinct.** Loading, reloading, missing, error and zero stay separate from
   fetch to display. Never turn one into another.
7. **Format through shared `Intl` formatters.** One reused instance per kind of value, with an
   explicit locale and time zone wherever the server renders it. Compared numbers use tabular
   figures, and a value never wraps away from its sign or unit.
8. **Server-rendered layout uses CSS media queries**, not JavaScript ones, so phones don't flash
   the desktop layout.
