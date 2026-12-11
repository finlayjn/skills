# Setup, APIs and features

## Versions

- LayerChart 2 needs Svelte 5. From 2.10.0 it needs Svelte 5.57.0+ (it uses Svelte's
  `createContext` instead of `runed`), and works with SvelteKit 2 and 3.
- Projects with `experimental.async` need Svelte 5.58.1+ (see `data.md`).
- Tailwind is optional since 2.0: components ship default styles.

## Docs for agents

- Use the version-matched docs, not memory: `https://www.layerchart.com/llms.txt` (index), any
  docs page with `/llms.txt` appended, and `https://www.layerchart.com/docs/llms.txt` (all docs).
  The old `next.layerchart.com` host no longer resolves.
- Renamed in 2.0: the `get*Context` functions became `getChartContext`, `bind:brushContext`
  became `bind:state`, `Connector` became `Link`, `isVertical` became `valueAxis`.
- 2.3.0: `seriesLayout="auto"` is the default and stacks `Area` and `Bars` automatically.
  `Legend` with an ordinal `c` scale draws swatches; `variant="ramp"` gives the old look.
- 2.6.0: the `z` grouping channel became `g` (`<Spline g="id">`).

## Styles

- daisyUI 5 projects import `layerchart/daisyui-5.css`, so marks use the theme's colors.
- Other projects import `layerchart/core.css` (2.0.1+). Without a preset, marks draw in
  `currentColor`.

## SSR

- Charts don't render on the server unless `ssr` is set (default `false`). `ssr` on the
  simplified charts needs 2.7.0+.
- For static or Open Graph images, follow the SSR Images guide; it needs an explicit width and
  height.

## Tooltips

- `bisect-x`, the line and area default, needs data sorted by x. Use `quadtree-x` for unsorted
  data.
- Use `quadtree` rather than `voronoi` for large scatters.
- On live charts, set `motion="none"` on `Tooltip.Root` if the spring's lag behind the pointer
  is unwanted.

## Synced charts

- `<ChartGroup>` (2.3.0+) syncs tooltip, highlight, brush and zoom across the charts inside it.
  Use it instead of sharing state between charts by hand.

## Sources

- https://www.layerchart.com/llms.txt
- https://www.layerchart.com/docs/guides/LLMs
- https://www.layerchart.com/docs/guides/migrations/v1-to-v2
- https://www.layerchart.com/docs/getting-started
- https://www.layerchart.com/docs/components/Chart (`ssr`)
- https://www.layerchart.com/docs/guides/ssr-images
- https://www.layerchart.com/docs/guides/tooltip
- https://www.layerchart.com/docs/guides/chart-group
- https://github.com/techniq/layerchart/releases (2.0.0, 2.0.1, 2.3.0, 2.6.0, 2.7.0, 2.10.0)
