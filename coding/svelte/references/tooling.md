# Tooling

## Markup

- `{@const}` is legacy since Svelte 5.56. Use declaration tags, which work anywhere in
  markup: `{const area = box.width * box.height}`, or `{const label = $derived(…)}` and
  `{let draft = $state(…)}` when the value must be reactive.
- A `{#snippet}` written inside a component's tags becomes a prop of that component. Shared
  snippets go at the template root, or svelte-check reports "X does not exist in Props".
- Svelte 5.57.2 and earlier, server render: the `style:` shorthand on a `$derived` (or
  `$derived.by`) of the same name prints the derived's function, not its value, so the style is
  missing until hydration (`const color = $derived(…)` with `style:color`). `style:color={color}`
  compiles right, but Prettier rewrites it to the shorthand, so name the variable differently
  (`style:color={tint}`). Props and `$state` aren't affected. Remove this note once a Svelte
  release fixes it.

## Whitespace

Svelte 5 removes whitespace at the start and end of every fragment: an element's content, each
`{#if}`, `{:else}` and `{#each}` body, and a snippet. Whitespace between nodes inside a fragment
is kept, collapsed to one space; whitespace between two `{expressions}` is kept as written.
That breaks separators written as they would be in HTML:

- `<span> · {note}</span>` renders `<span>· 16 trades</span>`, glued to whatever comes before.
- `{price}{#if pct}\n  · {pct}%{/if}` renders `64,250· 2.1%`: the newline opens the block, so
  it goes.
- `4<span class="sr-only"> winning trades</span>` reads as "4winning trades".

To keep the space:

- Put the separator and its spaces in an expression: `` <span>{` · ${note}`}</span> ``.
- Or leave the space outside the block, between nodes: `{price} {#if pct}· {pct}%{/if}`. A
  formatter that moves `{#if` to its own line keeps it (the newline sits between nodes).
- Or lay the pieces out in a flex row with `gap-*`, with the separator as its own
  `aria-hidden` item.
- For screen-reader text, give the whole phrase to one element (`<span class="sr-only">4
  winning trades in a row</span>`, with the visible number `aria-hidden`) rather than
  relying on a space between elements.

When unsure, compile the snippet with the project's `svelte/compiler` (`generate: 'server'`)
and read the output string.

## Autofixer

- Run the autofixer with `--async` when the project enables async Svelte, and with the
  project's exact Svelte version, or it reports false problems such as "await in `$derived`".

## Checks and lint

- The gates are a format check, ESLint, svelte-check (0 errors, 0 warnings), tests when
  behaviour changes, and the autofixer over changed components. The repo's AGENTS.md has the
  exact commands.
- A phantom "X is unknown" after changing a load's return type is a stale `./$types`: run
  `svelte-kit sync`.
- Only ESLint catches unused imports and orphaned helpers after a refactor; svelte-check
  doesn't.
- Prettier can move a `// eslint-disable-next-line` off the line ESLint reports. Wrap the
  element in a block `eslint-disable` / `eslint-enable` instead.
