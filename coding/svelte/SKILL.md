---
name: svelte
description: "Svelte 5 and SvelteKit 3 rules beyond the official svelte-core-bestpractices skill: avoiding effects (including inside chart and third-party libraries), attachments, reactive collections, external streams, shared state and remote functions. Load whenever writing, editing or reviewing .svelte, .svelte.ts or .svelte.js files or SvelteKit routes, alongside the official Svelte plugin."
title: "Svelte"
category: coding
tags: ["svelte", "sveltekit"]
globs: ["**/*.svelte", "**/*.svelte.ts", "**/*.svelte.js", "**/+*.ts", "**/+*.js", "**/*.remote.ts"]
metadata:
  date: 2026-11-24
---

# Svelte

This skill adds to the official Svelte plugin (`/plugin marketplace add sveltejs/ai-tools`, then
`/plugin install svelte`), which provides the `svelte-core-bestpractices` skill, the Svelte MCP
and its autofixer. Load both. Where this skill is stricter, follow this one. If the official plugin
isn't available, say so before writing Svelte code.

Code targets Svelte 5.57+ and SvelteKit 3. In a project still on SvelteKit 2, flag code that will
break on upgrade rather than adding more of it.

When you're unsure whether a rule applies, read the matching reference before writing code:

- `references/reactivity.md`: effects, attachments, reactive collections, external streams,
  shared state.
- `references/sveltekit.md`: page data, remote functions, refreshing after mutations, loads,
  error boundaries, navigation.
- `references/tooling.md`: declaration tags, snippets as props, whitespace in markup, the
  autofixer, checks and lint.

## Rules that always apply

1. **Effects are a last resort.** Before writing `$effect`, use the replacement that fits:
   `$derived` (writable when it needs resetting), an event handler or function binding, an
   attachment for DOM and third-party libraries, `<svelte:window>` or `<svelte:document>` for
   global listeners, `createSubscriber` for anything outside Svelte. An effect you still need
   never writes state it reads, directly or through the functions it calls.
2. **Libraries hide effects.** Attachments, chart components and other library callbacks run
   inside effects. A value they write and also read loops: keep it in a plain variable unless
   the template reads it.
3. **Reactive only when read reactively.** Use `$state` only for values the template, a
   `$derived` or an effect reads. Bookkeeping stays in plain variables, `Map` and `Set`. Large
   data that's replaced whole uses `$state.raw`.
4. **External streams use `createSubscriber`**, so they start when something reads them and stop
   when nothing does.
5. **Shared state** lives in classes with `$state` fields in `.svelte.ts` files, provided through
   `createContext`. Never module-level state that can leak between users during SSR.
6. **Page data comes from `load`.** A page's initial data, and anything the URL determines,
   comes from a server load. Queries are only for data fetched later, on demand.
7. **Remote functions are `query` and `command` only**, never `form` or form actions. Validate
   every input with a schema and authorize inside every function.
8. **A command refreshes everything it changes, in the same request.** It refreshes nothing by
   default: refresh or set the affected queries inside it, and invalidate the affected loads by
   key.
9. **Whitespace at the edges of an element or block is dropped.** Svelte trims the start and
   end of every element's content and every `{#if}`/`{#each}` body, so `<span> · {x}</span>`
   renders `·x` glued to the text before it. Put a separator and its spaces inside an
   expression (`` {` · ${x}`} ``), or space items with `gap-*` in a flex row.
