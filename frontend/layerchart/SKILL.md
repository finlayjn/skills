---
name: layerchart
description: "LayerChart 2 rules for Svelte 5: feeding chart data, animation, large and streaming series, rendering layers, bundle size, tooltips, SSR and synced charts. Load whenever writing, editing or reviewing code that imports from layerchart or @layerchart/*, alongside the svelte skill."
title: "LayerChart"
category: frontend
tags: ["layerchart", "svelte", "charts", "data-visualization"]
metadata:
  date: 2026-11-24
---

# LayerChart

Rules for LayerChart 2 (stable since 2.0.0; written against 2.11.0). Load the `svelte` skill
too: most chart problems are Svelte reactivity problems, and its rules apply inside charts.

Read LayerChart's version-matched docs before writing chart code, not training-era memory:
`https://www.layerchart.com/llms.txt` (index), `/llms.txt` after any docs page, and
`https://www.layerchart.com/docs/llms.txt` (all docs in one file). 2.0 renamed several v1 and
`next` APIs, and later 2.x releases renamed more.

When you're unsure whether a rule applies, read the matching reference before writing code:

- `references/data.md`: where data and accessors go, `$state.raw`, async data, effects,
  `bind:context`, restarting feeds, rolling windows.
- `references/performance.md`: animation and `motion`, per-row marks, point counts, Canvas
  and WebGL, bundle size, lazy loading, formatters, profiling.
- `references/setup.md`: versions and renamed APIs, styles, SSR, tooltips, synced charts.

## Rules that always apply

1. **Data and accessors go on `Chart`** (`data`, `x`, `y`, `series`), not on each mark. Data
   or accessors set on a mark register after the first render, so the chart renders twice.
2. **Charts get plain, synchronous data.** Resolve async data in a parent and pass plain
   arrays. Never feed chart data from an `$effect`. Data that streams or is large lives in
   `$state.raw` and is replaced whole.
3. **Async Svelte needs Svelte 5.58.1+.** With `experimental.async`, earlier versions let a
   pending batch make deriveds recompute on every read, which LayerChart's derived graph turns
   into a freeze.
4. **Animation is opt-in.** `motion` defaults to none, so `motion: 'none'` does nothing (since
   2.1.1). Don't opt into `motion="tween"` on a line or area whose data streams.
5. **Per-row marks cost on large series.** `points`, `<Points>` and `<Labels>` draw one node per
   row; the hover highlight doesn't. Cap or bucket points for SVG, and use Canvas or WebGL for
   dense data.
6. **Don't feed `Chart` props back from `bind:context`.** A prop derived from a value the chart
   computes from that prop loops.
7. **Charts not needed at first paint load lazily**, through a dynamic import.
8. **Measure before optimizing.** Turn on `profile` on the simplified charts and check the
   bundle before changing code.
