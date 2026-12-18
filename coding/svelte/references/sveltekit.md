# SvelteKit

## Where page data comes from

- A page's initial data, and anything the URL determines (the record, pagination, sorting,
  filters, a selected tab), comes from a server `load` that calls plain server functions.
  Pagination, sorting and filters live in the URL and are resolved in the load.
- Whatever the page shows on first render also comes from its load, even when the URL doesn't
  determine it (an always-visible dropdown's options). A query that runs as a component mounts
  is a second request after the load on every client navigation.
- Queries are for data fetched later, on demand: an opened dialog's options, search as you
  type, "load more", a lookup from an event handler.
- Never load page data with a page-level `$derived(await query())`. Svelte holds every update
  that depends on an awaited value until it resolves, so a slow query makes the whole page
  feel stuck, and each query is its own request where server loads share one.
- Revisit this rule once remote functions and async Svelte leave experimental (planned for
  Svelte 6). The official docs already show queries loading page data.

## Remote functions

- Use `query` and `command` only: no remote `form` functions and no form actions. Forms
  submit through an `onsubmit` handler that calls a `command`.
- Prefer remote functions to `+server.ts` routes. Use a route only when a remote function
  can't do the job (streaming a file, say), and say why first.
- Validate every remote function's input with a Standard Schema (valibot, zod and the like).
  Invalid input gets a generic 400; the details reach `handleError`.
- Authorize inside every remote function that needs it. A query can't read `url`, `params` or
  `route`, and in a command they describe the calling page, so never authorize from them.
- A `command` can't redirect. Check auth with `error(401)`, and navigate on the client after
  the command resolves.
- Remote files can live anywhere except inside a `server` directory.
- Read a query with `await`, in the template, a `$derived` or an event handler. Queries are
  cached while in use (`getX() === getX()`), so you don't need to keep a reference to refresh
  one. If you read `.current` instead, hold the query object and read it in a reactive
  context: `.current` read once from an event handler never starts a fetch.
- Holding means a reference that lives as long as the reads: a field, or a `$derived` that
  returns the query object itself. `await` pins the cache entry, `.current` doesn't: it stays
  cached only while some query object for it is alive. A getter that returns `getX()`, or
  `$derived(getX().current)`, makes a fresh object on every read and keeps none, so the entry
  can be garbage-collected and evicted. The next read then refetches, and that fetch can land
  after a command's `getX().set(...)` and put the old value back: a toggle that flips back
  until the page reloads. Store it once (`#x ??= getX()`) and read `.current` from that.
- A query's argument is its cache key. Never build it from `Date.now()` or anything else that
  changes on every evaluation; pass stable arguments and refresh when the data must be newer.
- Never call a remote function from an `$effect` or anything it calls. Commands can't be
  called during render.
- A `*.remote.ts` file must be reachable through a static import: if a dynamically imported
  component is its only importer, the build fails with "Expected to find metadata for remote
  file". Call it from a statically imported parent and pass the data down. (Seen on Kit 2;
  recheck on Kit 3.)
- Use `query.batch` when many components ask for items of the same kind, so the server makes
  one call instead of one per item.

## After a mutation

A `command` refreshes nothing unless you tell it to. Before writing one, list everything it
changes, and refresh all of it as part of the same request:

- **Query data:** inside the command, call `getX(arg).refresh()`, or `getX(arg).set(result)`
  when the command already has the new value. The client receives the updated values with the
  command's response.
- **Instances only the client knows about** (a filtered list): call the command with
  `.updates(getX(arg))`, adding `.withOverride(…)` for an optimistic update, and accept them on
  the server with `requested(getX, limit)`. Handle every requested update the command changes:
  one the server doesn't refresh or set is silently left stale (only those past `limit`
  fail on the client). (Seen on Kit 2.65; recheck on Kit 3.)
- **Load data:** the load declares `depends('app:<key>')`, and the client calls
  `invalidate('app:<key>')` once the command resolves (or `goto(url, { invalidate: [...] })`
  when it navigates next).
- `refreshAll()` reruns every load and every active query. Use it only when the change is too
  broad to target.

## Loads

- A layout server load that reads `url` reruns on every navigation, along with every load that
  awaits `parent()` from it. Keep path rules in a universal `+layout.ts`, read the URL in a
  server load through `untrack(() => url.pathname)`, and read a parent that reruns on every
  navigation through `untrack(() => parent())` when nothing you need from it changes.
- Kit tracks query parameters one by one: a load that reads `?view=` doesn't rerun when only
  `?sheet=` changes.
- Call `await parent()` after starting work that doesn't depend on it, to avoid a waterfall.
- Promises returned from a server load stream to the browser. A universal load's promises
  don't stream during SSR (the load reruns in the browser): stream from a server load, or
  fetch in the browser after render.
- During SSR, reading a response header in a universal load throws unless
  `filterSerializedResponseHeaders` in `hooks.server.ts` allows it (only `content-type` by
  default). When a load fails only on first paint, check this.
- Data from a host that sends no CORS headers is fetched in a server load. A universal load
  works during SSR and fails on client navigation.
- Protect a group of routes in the `handle` hook, or guard each `+page.server` load. Never
  rely on a layout load or a layout redirect: layout and page loads run at the same time, and
  the page load still runs when the layout throws.

## Rendering and errors

- Give each independent async region its own `<svelte:boundary>` with a `pending` snippet, in
  the component that owns it, rather than awaiting at page level.
- Wrap independent panels in a `<svelte:boundary>` with a `failed` snippet offering "Try
  again", so one broken panel doesn't take down the page. Keep an `+error.svelte` inside the
  app shell so the shell stays on screen.

## Navigation

- Treat `svelte/no-navigation-without-resolve` as an error. Build links and `goto` targets with
  `resolve('/clients/[id]', { id })`. When `resolve()` can't express the target, use a scoped
  lint disable with a reason.
- Anything that navigates is a real `<a href>`, not a click handler.
- Never call `stopPropagation()` on an `<a>`: the router listens on the document, so the link
  falls back to a full page load. A row-click handler ignores clicks that start on nested
  links and controls instead.
- A navigation that only changes the query string keeps focus and scroll:
  `goto(url, { reset: false })`.
- UI state in the URL without running loads: `goto(url, { shallow: true, replace: true,
  state })`; add `persistState: true` to keep `page.state` across a reload. Use a non-replacing
  shallow `goto` for overlays that Back should close. Build the URL from component state, not
  `page.url`, which a shallow update leaves unchanged. Shallow navigations fire the navigation
  hooks; check `shallow` where that matters.
- Links that end in a redirect to another origin (an OAuth or SSO start) are plain `<a>` with
  `data-sveltekit-reload`. (Seen on Kit 2; recheck on Kit 3.)
- Redirects to another origin need the `external` option; never pass it with a value the user
  supplied.
- When a navigation changes identity (signing in as someone else, switching role), force a full
  page load so no client state carries over. Run that check after client navigations only, or a
  reload loops.
- Constrain route params with matchers, declared in `src/params.ts` with `defineParams`.
- View transitions start from `onNavigate`: return a promise that resolves once
  `document.startViewTransition` has started, only where the browser supports it and never
  under `prefers-reduced-motion`. Skip shallow navigations (`navigation.shallow`). Name only
  the parts that morph, only while the transition runs, and call `flushSync()` after naming
  them, before starting the transition. The `web-ui` skill's `references/view-transitions.md`
  covers names, snapshots and motion.
- The browser restores only the window's scroll position. Reset or restore inner scrollers
  yourself on navigation (`afterNavigate`, or `snapshot` to restore them on Back).
