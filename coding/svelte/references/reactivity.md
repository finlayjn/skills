# Reactivity

## Effects

- Effects are for work outside Svelte that has no better hook: drawing on a canvas, calling a
  library that has no element to attach to, analytics.
- A timer whose interval depends on state is an `$effect` that returns a teardown. A fixed timer
  can start in `onMount`.
- Never wrap an effect's body in `if (browser)`: effects don't run on the server.
- An effect that reads and writes the same state invalidates itself until Svelte throws
  `effect_update_depth_exceeded`. The write is often hidden in a function the effect calls.
  `untrack` is a last resort, not a fix.
- `{#key}` remounts everything inside it, so it's expensive. To re-run logic when a value
  changes, use `$derived`. Keep `{#key}` for transitions or a remount you actually need.
- To see why an effect or derived re-runs, add `$inspect.trace(label)` as its first line.

## Replacing effects that sync state

- A value computed from other state is `$derived` (`$derived.by` for more than an expression).
- To reset a value when its source changes but still let the user change it, assign to a
  writable `$derived` (Svelte 5.25+). An input seeded from the URL:
  `let query = $derived(search)` with `bind:value={query}`.
- "Default until the user picks": `let picked = $state<Mode | null>(null)` and
  `const mode = $derived(picked ?? fallback)`.
- Show a derived value instead of correcting stored state.
- Two values that drive each other use a function binding:
  `bind:value={() => left, (value) => (spent = total - value)}`.
- `MediaQuery` replaces a `matchMedia` effect, but it can't know the right value during SSR,
  so content may change on hydration. Hide parts by screen size with CSS (`max-lg:hidden`),
  not `{#if}` on a media query, or phones flash the desktop layout.

## Attachments

- `{@attach}` replaces `use:` actions and is the place to sync the DOM or a third-party library
  with state, including opening and closing a `<dialog>`.
- An attachment runs in an effect and re-runs whenever state it reads changes, including the
  arguments passed to the function that creates it.
- For expensive setup, pass a getter and read it in a nested `$effect`, so only the update
  re-runs.
- A value the attachment writes and also reads stays a plain variable unless the template
  reads it. Guard async work against starting twice.
- `bind:this` is fine for a plain element reference.

## Reactive collections

- `SvelteMap` and `SvelteSet` only for collections the template reads, created as fields and
  written from event handlers or callbacks. Their values aren't deeply reactive.
- Bookkeeping (pending sets, subscription counts) uses plain `Map` and `Set`. The
  `svelte/prefer-svelte-reactivity` lint rule ignores ones that stay inside a function; for a
  field, disable it on that line and give the reason.

## `$state` and `$state.raw`

- Deep `$state` wraps every object in a proxy, which costs time on large data. Data that's
  only ever replaced (API responses, chart series) uses `$state.raw`.
- Deep `$state` stores a proxy, not the object assigned to it, so `state === original` is
  always false (only a dev-mode warning, `state_proxy_equality_mismatch`, says so). When
  identity matters (a token for "is this still the latest request?"), hold it in `$state.raw`,
  or compare a key instead.

## Props and page data

- Treat props as changing: values computed from them are `$derived`, not `const`.
- SvelteKit reuses page and layout components when you navigate, so values computed from
  `data` must be `$derived` too.

## External streams

- Wrap a WebSocket, observer or event source in a class whose getter calls the subscribe
  function from `createSubscriber`. `start` opens the source and returns the cleanup. The
  source opens when the first reader appears, is shared by every reader, and closes when the
  last one goes.
- `start` runs once, so state it reads doesn't restart it. To reconnect when an input changes,
  derive a new instance from that input.
- Readers that swap during a navigation (a chart on both the old and the new page) can overlap:
  the new one subscribes before the old one unsubscribes. With a server-side subscription keyed
  by topic, the late unsubscribe drops the new reader's too. Own the subscription in one shared
  store that counts its readers, and release it a few seconds after the last one leaves, so a
  page change reuses it instead of resubscribing.
- A shared clock is the same pattern: one ticking source that runs only while something reads
  it, instead of a `setInterval` per component.
- Imperative work tied to a component and to navigation can run from `onMount` plus
  `afterNavigate`. Since SvelteKit 3, shallow routing also fires `afterNavigate`; check the
  navigation's `shallow` property when that matters.

## Shared state

- Shared or long-lived state lives in classes with `$state` fields in `.svelte.ts` files,
  created once in the layout that owns it and provided with `createContext` (Svelte 5.40+).
- A context getter only works during the initialisation of components below the one that set
  it.
- Mutate a shared object's fields; reassigning the object breaks the link.
- Components read shared state and render it. They don't copy it into local `$state`.
- Read app state from `$app/state` (`$app/stores` is gone in SvelteKit 3) and `browser` from
  `$app/env`.

## Lists

- Keyed `{#each}` blocks with a stable id, never the index. Updating objects in place is only
  needed where identity matters beyond the key.
- Don't destructure an item you bind to.
