# Components

## Renamed and removed v4 classes

Nothing warns about these: Tailwind and daisyUI ignore unknown classes, and
`@tailwindcss/upgrade` doesn't migrate daisyUI names. When editing older code, search for them.

- Renamed, so the old name silently loses its styling:
  - `card-bordered` → `card-border`, `card-compact` → `card-sm`.
  - `tabs-bordered` → `tabs-border`, `tabs-lifted` → `tabs-lift`, `tabs-boxed` → `tabs-box`.
  - Menu item `active`, `disabled`, `focus` → `menu-active`, `menu-disabled`, `menu-focus`.
  - Avatar `online`, `offline`, `placeholder` → `avatar-online`, `avatar-offline`,
    `avatar-placeholder`.
  - `btm-nav` → `dock`, `btm-nav-active` → `dock-active`.
- Removed: `form-control`, `label-text` and `label-text-alt` (use `fieldset`,
  `fieldset-legend` and `label`); `btn-group` and `input-group` (use `join`); table row
  `hover` (use `hover:bg-base-300`); `artboard` and `phone-*`.
- No-ops: `input-bordered`, `select-bordered`, `textarea-bordered` and `file-input-bordered`.
  Those controls have a border by default now; `*-ghost` removes it. Delete them when you touch
  the line.
- `footer` is vertical by default: add `footer-horizontal` at a breakpoint
  (`md:footer-horizontal`).

## Forms

- Label a select by wrapping it, so the label sits inside the control:
  `<label class="select"><span class="label">Type</span><select>…</select></label>`.
- Group a field with `fieldset`, `fieldset-legend` and a `p.label` for the hint.
- A field's corners come from `--radius-field`. With a large radius (pill fields), a borderless
  `input` showing display-size text clips it to the pill: give it `rounded-none`, and draw the
  focus ring on a wrapper (`has-[input:focus-visible]:outline-*`).

## Modals

How `<dialog>` opens, closes and tears down (close watchers, `closedby`, invoker commands) is in
the `web-ui` skill. This section covers only what depends on daisyUI's CSS.

- daisyUI's preferred modal is `<dialog class="modal">` opened with `showModal()`. 5.6+ also
  has a non-modal popover modal, `<div class="modal" popover>`.
- Both live in the top layer, so an element a library portals to `<body>` (a date picker, a
  toast) renders beneath them; `showModal()` also makes it inert. Only in that case use the
  class-driven `modal-open`, which stays out of the top layer.
- Closing a `<dialog>` doesn't close modal dialogs opened inside it, and `.modal` keeps them
  visible (`display: grid`, and `visibility: visible` on `[open]`). Close nested modals first.
- Before 5.7.3, `.modal[open] .modal-box` matched every nested box: a nested modal didn't
  animate, and placement classes (`modal-bottom`, …) leaked into it. 5.7.3+ uses direct-child
  selectors. Upgrade rather than work around it, and delete old workarounds after upgrading.
- A modal created and opened at once (rendered conditionally, then opened on mount) has no
  closed state to transition from. daisyUI's own `@starting-style` fades the overlay in but not
  the box, so add one for the box only, matching your placement's closed values:
  `@starting-style { .modal[open] > .modal-box { opacity: 0; scale: 0.95; } }`.
- `.modal` keeps transitioning `overlay` and `visibility` (`allow-discrete`) after `close`
  fires. Before removing it from the DOM, await
  `Promise.all(el.getAnimations({ subtree: true }).map((a) => a.finished))`. Since 5.8 the
  transitions only run under `prefers-reduced-motion: no-preference`, so the list can be empty:
  never index into it.
- daisyUI locks page scroll while a modal (`[open]`, `modal-open`, `:popover-open`, `:target`)
  or a drawer is open: a `:root:has()` rule sets `--page-scroll-lock`, which the
  `rootscrolllock` base module reads. Don't add a second lock (`overflow-hidden` on `body`, a
  scroll-lock library). Excluding `rootscrolllock` removes it.
- `.modal-box` already sets `overscroll-behavior: contain`. Give other scrollers inside a modal
  `overscroll-contain` so scrolling doesn't chain to the page.

## Sources

- https://daisyui.com/docs/upgrade/
- https://daisyui.com/components/label/, https://daisyui.com/components/modal/
- https://daisyui.com/llms.txt ("Modal"), https://daisyui.com/docs/config/
- https://github.com/saadeghi/daisyui/issues/4637 (nested modal selectors, 5.7.3)
- daisyUI 5.8.2 package CSS: `components/modal.css`, `drawer.css`, `base/rootscrolllock.css`
- https://html.spec.whatwg.org/multipage/interactive-elements.html#close-the-dialog
