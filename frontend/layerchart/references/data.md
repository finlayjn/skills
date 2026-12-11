# Feeding chart data

## Where data and accessors go

- Pass `data` and the accessors (`x`, `y`, `series`, `c`, `g`) to `Chart` or the simplified
  chart (`LineChart`, `AreaChart`, `BarChart`…). Marks read them from the chart context.
- Data or accessors passed to a mark register after the first render, so the chart renders
  twice. Give a mark its own data only when it really plots different rows.
- Line and area tooltips use `bisect-x` by default, which needs data sorted by x. Sort time
  series before passing them (see `setup.md` for the other modes).

## State for chart data

- Data that streams or is large lives in `$state.raw` and is replaced whole:
  `points = [...points.slice(-max + 1), next]`. Deep `$state` wraps every row in a proxy and
  tracks every field read (Svelte's documented guidance).
- LayerChart's own streaming example pushes into deep `$state` and splices in place. Don't copy
  that for large or long-running data.
- Values computed from data (series, domains, buckets) are `$derived`, not copies kept in
  `$state`.

## Async data (Svelte specific)

- Resolve async data in a parent and pass the chart plain arrays and synchronous deriveds.
  Data the URL determines comes from `load`. Any other `await` stays local to a small subtree
  around the chart, not a page-level `$derived(await …)`.
- Reason: with `experimental.async`, while one batch was pending, deriveds re-ran on every
  read, and a chart's deep derived graph made that grow without bound. The page froze; the
  chart wasn't torn down. Svelte 5.58.1 fixes it. Keep the structure anyway, and re-test old
  workarounds after upgrading.
- Later updates of an `await` are globally coordinated: the old UI stays until the new value
  resolves, and the `pending` snippet doesn't come back. A chart doesn't need its own loading
  guard for refreshes.
- On a SvelteKit 3 pre-release, use one released after 2026-08-27, which fixed a related
  trigger.

## Effects and `bind:context`

- Never feed chart data from an `$effect`. Marks run their own internal effects, so a write
  from yours can loop through them (the `svelte` skill's "libraries hide effects" rule).
- Don't derive `Chart` props from `bind:context`. Padding computed from `context.yDomain`, for
  example, throws `derived_references_self` in 2.11.0. Compute the value from your data
  instead. A `padding="auto"` that fits axis labels is pending after 2.11.0.
- To sync tooltip, highlight, brush or zoom across charts, use `<ChartGroup>`, not shared state
  wired up with effects.

## Live feeds

- Keep a feed (WebSocket, polling, simulation) in a class outside the chart, wrapped with
  `createSubscriber` as the `svelte` skill describes. The chart only reads its current array.
- To restart a feed when an input changes, derive a new feed instance from that input. Don't
  remount the chart with `{#key}`: it rebuilds the whole chart tree, and it doesn't cure async
  freezes.

## Rolling windows

- When figures depend on the visible window (change over the window, point counts, min and
  max), truncate the data to the window and interpolate a point at the window's edge, so the
  line starts at the edge.
- When the problem is only visual (marks drawn past the plot area), wrap the marks in
  `<ChartClipPath>`. It clips marks to the plot area and leaves the axes alone; `full` also
  includes the padding. The simplified charts already wrap their marks in it, but it's off
  unless `brush` or a domain `transform` is set.
- `clip` on `Chart` or `Svg` sets `overflow: hidden` on the whole layer, which can crop axis
  labels.
- SVG and HTML layers clip by default when `transform` (pan and zoom) is set (2.9.0+).

## Sources

- https://www.layerchart.com/docs/guides/data
- https://www.layerchart.com/docs/components/LineChart/perf-streaming/llms.txt
- https://www.layerchart.com/docs/components/ChartClipPath
- https://www.layerchart.com/docs/components/Svg
- https://www.layerchart.com/docs/guides/chart-group
- https://svelte.dev/docs/svelte/$state#$state.raw
- https://svelte.dev/docs/svelte/$effect
- https://svelte.dev/docs/svelte/await-expressions
- https://github.com/sveltejs/svelte/issues/18997 (fixed in https://github.com/sveltejs/svelte/releases/tag/svelte%405.58.1)
- https://github.com/techniq/layerchart/issues/895
- https://github.com/techniq/layerchart/issues/1009
- https://github.com/sveltejs/kit/issues/16854, https://github.com/sveltejs/kit/pull/16958
