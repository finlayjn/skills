# Performance

Measure first: set `profile` on a simplified chart (`LineChart`, `AreaChart`…) to log its
render time, and check the bundle, before changing code.

## Animation and `motion`

- `motion` defaults to none on marks, `Chart` and the simplified charts. The exception is the
  tooltip, which follows the pointer with a spring by default.
- The old advice to set `spline: { motion: 'none' }` is obsolete since 2.1.1. Before 2.1.1,
  `Spline` built a path tween on every data change whatever `motion` was set to and discarded
  it, so the setting never removed the cost. Since 2.1.1 it builds one only when `motion` asks.
- Don't opt into `motion="tween"` on a line or area whose data streams: each update
  interpolates the whole path.
- Marks without a `motion` prop (check the component's API table; `Threshold` is one) don't
  animate. To animate them, tween the data yourself with `Tween` from `svelte/motion` and pass
  the current value.

## Large series

- Per-row marks are the cost: `points` on a simplified chart, `<Points>` and `<Labels>` draw one
  node per row. Leave them off large series.
- The hover highlight draws one circle at the hovered row per visible series, not one per row.
  Turning off `highlight.points` only matters with many series.
- SVG struggles with large data. Cap the points you draw, and bucket (for example min, max and
  last per time bucket) rather than drop rows, so peaks survive. Pick the cap from measurement.
- For dense data, use Canvas: import from `layerchart/canvas`, or set
  `setSettings({ layer: 'canvas' })`.
- For hundreds of thousands of marks, or 3D, use `@layerchart/webgl` (2.11.0+). It has no SSR,
  no screen-reader access, and browsers cap WebGL contexts per page, so don't use it for many
  small charts.

## Bundle size and loading

- A simplified `LineChart` is roughly 80–90 KB gzipped. Load charts that aren't needed at first
  paint through a dynamic import (`{#await import('./Chart.svelte')}` or a lazy route).
- LayerChart already lazy-loads its heavy features (brush, transform, the default tooltip,
  voronoi and quadtree, `Points`, `Labels`, `Legend`). Don't wrap those yourself.
- Import from a per-layer sub-path (`layerchart/svg`, `layerchart/canvas`) to skip the layer
  dispatcher: a smaller bundle and faster mounts with many marks.
- Import geo, hierarchy, force and graph components from their sub-paths (`layerchart/geo`,
  `/hierarchy`, `/force`, `/graph`), which carry the heavy d3 dependencies.
- A `lazy` prop on `Chart` that builds off-screen charts only near the viewport is pending
  after 2.11.0. It defers building, not downloading.

## Formatters

- Build `Intl.NumberFormat` and `Intl.DateTimeFormat` once (module scope, or a `$derived` keyed
  on the locale) and reuse them. Creating one in a tick, tooltip snippet or `format` callback
  repeats costly setup on every call.
- LayerChart's preset format strings (`format: 'month'`, `'metric'`) avoid hand-written
  formatters for common cases.

## Sources

- https://www.layerchart.com/docs/guides/animation
- https://github.com/techniq/layerchart/pull/896 (2.1.1 tween gate)
- https://www.layerchart.com/docs/components/Threshold
- https://www.layerchart.com/docs/components/LineChart/large-series/llms.txt
- https://www.layerchart.com/docs/guides/layers
- https://www.layerchart.com/docs/guides/bundle-size
- https://www.layerchart.com/docs/components/LineChart (`profile`, format presets)
- https://github.com/techniq/layerchart/releases (2.1.1, 2.3.1, 2.9.2 mount fixes; 2.11.0 WebGL)
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/toLocaleString#performance
