# Styling

## Overriding components

- daisyUI 5 emits each component as `@layer utilities { .btn { @layer daisyui.l1.l2.l3 { … } } }`.
  Declarations outside a nested layer beat those inside it whatever the specificity, so a plain
  Tailwind utility on the element wins over the component.
- Never add Tailwind's `!` modifier (`bg-error!`). If a utility doesn't apply, look for the real
  cause: a misspelt or removed class, a name Tailwind didn't detect, or your own unlayered CSS.
- The same layering makes a utility beat the component's state rules for that property. `bg-*`
  on a `btn` also replaces its `:hover`, `:active`, `:disabled` and `:checked` backgrounds, so
  state feedback disappears.
- Recolour with a colour modifier first (`btn-primary`, `badge-warning`, `alert-error`).
- For a colour with no modifier, set the component's variable and let daisyUI derive the
  states: `btn [--btn-color:var(--color-teal-600)] [--btn-fg:white]`. These variables
  (`--btn-color`, `--btn-fg`, `--badge-color`, …) are undocumented: check the component's CSS in
  the installed version before relying on one.
- When you must set a raw utility, add the state variants it replaced (`hover:`, `disabled:`).
- To restyle a component everywhere, use `@utility btn { @apply rounded-full; }`.
- Don't `@apply` daisyUI component classes inside `@layer base`: Tailwind's preflight overrides
  them there, and daisyUI doesn't support it.
- Don't name your own classes after daisyUI components or parts (`card`, `hero`, `tab`,
  `modal`, `label`): every name generates CSS, so your element picks up the component's styles.
  New Tailwind utilities can collide too, as `tab-*` (Tailwind 4.3) did until daisyUI 5.6.5.

## Colour and contrast

- Pair every background colour with its `*-content` colour (`bg-warning text-warning-content`).
- Don't combine `dark:` with daisyUI colours: they already change with the theme. To make
  `dark:` follow daisyUI themes for raw Tailwind colours, define
  `@custom-variant dark (&:where([data-theme=<dark-theme>], [data-theme=<dark-theme>] *));`.
- Avoid Tailwind palette colours for text; they don't follow the theme. Keep them for content
  that must stay one colour in every theme, such as an SVG icon or a chart series.
- Before using a variant, check its contrast against each surface it will sit on:
  - Soft styles (`btn-soft`, `badge-soft`) are an 8% tint of the colour mixed into `base-100`,
    not into the surface beneath. They're faint on `base-100` (very faint on a near-black one),
    and a colourless soft badge is close to `base-200`.
  - `badge-ghost` has a `base-200` background and border, the same as `table-zebra` rows and
    `base-200` panels, where it disappears.
  - A default `badge` is `base-100` with a `base-200` border: a faint outline on `base-100`,
    nearly invisible on `base-200`.
  - `btn-ghost` has no background and no border until hover.
- Fade an icon with `opacity-*`, not a translucent colour (`text-primary/50`): opacity
  composites the icon as one layer, while an alpha colour darkens where stroked paths overlap.

## State

- daisyUI styles ARIA state attributes. Use them instead of state classes so the visual and
  accessible state can't disagree:
  - `aria-pressed="true"`, `aria-checked="true"` and `aria-current` (any value but `false` or
    empty) look like `btn-active` on a `btn` (daisyUI 5.7.38+).
  - `aria-current` looks like `menu-active` in a `menu` and `dock-active` in a `dock`
    (5.7.38+); `tab` styles `aria-current` and `aria-selected="true"`.
  - `aria-disabled="true"` looks disabled on `btn` and `dock` items, also in forced-colours mode
    (5.8+).
- Menus have no ARIA equivalent for disabled items: keep `menu-disabled` there.
- On a native `<button>`, `disabled` already styles it. Which attribute to choose is in the
  `accessibility` skill.
- Don't add `transition-colors` or another `transition-*` property utility to a `toggle`: it
  replaces the toggle's own `transition` list, which animates `grid-template-columns`, so the
  knob jumps.

## Sources

- https://daisyui.com/llms.txt
- https://daisyui.com/docs/customize/
- https://daisyui.com/docs/changelog/ (5.6.5, 5.7.38 to 5.7.40, 5.8.0)
- daisyUI 5.8.2 package CSS: `components/button.css`, `badge.css`, `table.css`, `toggle.css`,
  `menu.css`, `tab.css`, `dock.css` (https://registry.npmjs.org/daisyui/-/daisyui-5.8.2.tgz)
- https://github.com/saadeghi/daisyui/issues/4812 (`@apply` in `@layer base`)
- https://github.com/saadeghi/daisyui/issues/3657 (layering)
- https://developer.mozilla.org/en-US/docs/Web/CSS/opacity
