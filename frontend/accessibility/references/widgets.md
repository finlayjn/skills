# Widgets

Use a native element when one exists (`<button>`, `<select>`, `<dialog>`, `<details>`,
`popover`); otherwise follow the APG pattern in full. CSS-only libraries such as daisyUI give
their tabs, dropdowns and tooltips no ARIA state or keys (see the `daisyui-rules` skill).

## Dialogs

Building and syncing a native `<dialog>` is in the `web-ui` skill.

- Name the dialog with `aria-labelledby` pointing at its heading.
- Put `autofocus` on Close, or on the heading (`tabindex="-1"`) for long content. Don't rely on
  DOM order: a search field that gets focus first raises the keyboard on phones.
- A modal `<dialog>` restores focus to the previously focused element on close. Step in only
  when focus moved before `showModal()` (the opener re-rendered or was disabled during an
  `await`) or the opener is gone: capture it in the click handler, else pick a logical place.
- Esc closes a modal. Browsers with close watchers (Chrome, Firefox 149+, Safari 27.3+) close
  it on a second Esc even when `cancel` is prevented.
- While a request runs, the user can still close the dialog; closing doesn't cancel the
  request. Show its result or error outside the dialog (an announced toast), and keep submit
  `aria-disabled` with a guarded handler until it settles, in state a reopened dialog sees.
- Block dismissal only when closing mid-request would lose the user's data. Then show the busy
  state and announce it. The `web-ui` skill covers how.

## Tabs

- Tabs that switch content in place follow the APG pattern: a named `role="tablist"` of
  `role="tab"` elements, each with `aria-selected` and `aria-controls`; panels are
  `role="tabpanel"` with `aria-labelledby` pointing at their tab, and `tabindex="0"` when they
  hold nothing focusable.
- Roving `tabindex`: the selected tab is `0`, the others `-1`. Left and Right move (wrapping),
  Home and End jump to the ends. Activate on arrow when panels show instantly; otherwise on
  Enter or Space.
- Tabs that switch pages are links in a named `<nav>`, with `aria-current="page"`.

## Menus, listboxes and comboboxes

- Site navigation is links in a `<nav>`, behind a disclosure button if needed. Never
  `role="menu"`, which is for application menus and changes how screen readers handle keys.
- Build menus, listboxes and comboboxes from their APG patterns, keyboard included.

## Hover content and dragging

- Content shown on hover or focus can be dismissed with Esc, stays while the pointer is over
  it, and stays until dismissed.
- Essential text never lives only in a tooltip or `title`. Use a toggletip button, a `popover`
  or visible text.
- Anything dragged (sortable lists, sliders, resizable panels, chart pan and zoom) has a
  single-pointer alternative: buttons, or keys on the focused element.

## Sources

- APG patterns (dialog, tabs, menus): https://www.w3.org/WAI/ARIA/apg/patterns/
- HTML dialog focusing steps: https://html.spec.whatwg.org/multipage/interactive-elements.html#dialog-focusing-steps
- MDN dialog: https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/dialog
- SC 1.4.13 Content on Hover or Focus: https://www.w3.org/WAI/WCAG22/Understanding/content-on-hover-or-focus.html
- SC 2.5.7 Dragging Movements: https://www.w3.org/WAI/WCAG22/Understanding/dragging-movements.html
