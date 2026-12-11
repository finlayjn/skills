# Tailwind setup

## Class detection

- Tailwind finds class names by scanning source files as plain text. A name assembled at
  runtime (`` `badge-${tone}` ``, `'btn-' + size`) is never generated. Map each case to a
  complete literal string instead: `{ ok: 'badge-success', late: 'badge-warning' }[tone]`.
- Tailwind skips `node_modules`. For a component package whose markup uses daisyUI or Tailwind
  classes, add `@source "../node_modules/<package>";` to the entry stylesheet.
- For class names that must exist but are never written literally (from a CMS, a database or
  user settings), use `@source inline("badge-{success,warning,error}");`. It accepts brace
  expansion and variants: `@source inline("{hover:,}bg-base-{200,300}");`.

## Stylesheets

- Keep one entry stylesheet with `@import "tailwindcss";` and `@plugin "daisyui";`. Each extra
  stylesheet that imports Tailwind is processed separately and emits the theme, base and
  utilities again.
- In a component `<style>` block (Svelte, Vue, Astro), add `@reference "<path to entry>.css";`
  before using `@apply` or theme functions. It makes the entry's theme and classes available
  without emitting any CSS. Or skip `@apply` and use the variables directly:
  `color: var(--color-primary);`.

## Custom variants

- A custom media variant you'll negate with `not-*` must be one parenthesised condition. Tailwind
  negates it by prefixing `not`, and `not (A) and (B)` is an invalid query that never matches.

  ```css
  /* not-wide: works */
  @custom-variant wide (@media ((min-width: 64rem) and (pointer: fine)));
  /* not-wide: silently never applies */
  @custom-variant wide (@media (min-width: 64rem) and (pointer: fine));
  ```

- Variants sort in registration order: built-ins (`not-*`, then the breakpoints) before every
  `@custom-variant`. So `wide:` beats `lg:` when both set the same property, but `not-wide:`
  loses to `lg:`. This comes from Tailwind's source (`variants.ts`), not its docs: check the
  generated CSS when the two overlap.

## daisyUI plugin config

- daisyUI 5.8+: if the project doesn't use `theme-controller`, turn off its selectors, which
  put `:root:has()` rules on every theme and slow style recalculation on large pages:

  ```css
  @plugin "daisyui" { exclude: themecontroller; }
  @plugin "daisyui/theme" { name: "brand"; themecontroller: false; /* … */ }
  ```

- In 5.8+, `include` and `exclude` match complete component names. Before 5.8, a name could
  match more than one component.

## Sources

- https://tailwindcss.com/docs/detecting-classes-in-source-files
- https://tailwindcss.com/docs/compatibility#vue-svelte-and-astro
- https://github.com/tailwindlabs/tailwindcss/blob/main/packages/tailwindcss/src/variants.ts
  (`negateConditions`, registration order)
- https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Media_queries/Using
- https://drafts.csswg.org/mediaqueries-4/#error-handling
- https://daisyui.com/docs/config/
- https://daisyui.com/docs/changelog/ (5.8.0)
