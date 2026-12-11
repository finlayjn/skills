# Versions

Check the installed versions in the lockfile before relying on a rule that names one. As of
2026-11-24 the latest releases are daisyUI 5.8.2 and Tailwind CSS 4.3.5.

## daisyUI 5.8 (2026-11)

Upgrade to 5.8 when you can; the official llms.txt still describes 5.7.x.

- Fixes duplicated CSS rules generated with Tailwind 4.3.3.
- Adds `exclude: themecontroller` and `themecontroller: false` (see `tailwind.md`).
- Excluding both `rootscrolllock` and `rootscrollgutter` also drops the scroll-lock setters.
- Puts transitions behind `prefers-reduced-motion: no-preference`, so `getAnimations()` can
  return an empty list.
- Shows `aria-disabled` buttons and dock items as disabled in forced-colours mode, among many
  other forced-colours fixes.
- `include` and `exclude` match complete component names.

## daisyUI 5.6 and 5.7 (2026-06 to 2026-10)

- 5.6.0: OTP, Megamenu and Aura components, the popover modal, selectable cards, tooltip
  alignment classes. `select` renders a customizable picker where `appearance: base-select` is
  supported; `appearance-none` keeps the native one.
- 5.6.5 fixes the clash between `tab` and Tailwind 4.3's `tab-*` utilities.
- 5.7.0 adds `menu-paged`. 5.7.3 fixes nested modals (see `components.md`).
- 5.7.38 to 5.7.40 style `aria-pressed`, `aria-current` and `aria-checked` as active states.
- 5.7.42 adds disabled styles for `input`, `select`, `textarea` and `file-input`.

## Tailwind 4.3 (2026-05)

- 4.3.0 adds `scrollbar-*`, `scrollbar-gutter-*`, `zoom-*`, `tab-*` and `@container-size`.
- 4.3.1 fixes `not-*` with `@container`. No 4.4 or 5 is announced.

daisyUI's roadmap lists Tailwind CSS 5 support, a bottom sheet, popover tooltips, the HTML
invoker API, View Transitions and `@scope`, without dates.

## Sources

- https://daisyui.com/docs/changelog/
- https://daisyui.com/docs/roadmap/
- https://github.com/tailwindlabs/tailwindcss/blob/main/CHANGELOG.md
