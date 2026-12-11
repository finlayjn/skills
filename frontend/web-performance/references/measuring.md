# Measuring

## Targets

- Field Core Web Vitals at p75 (good / poor): LCP 2.5 s / 4 s, INP 200 ms / 500 ms, CLS 0.1 /
  0.25. TBT and Speed Index are Lighthouse lab metrics, not Core Web Vitals.
- Lighthouse weights since version 10: TBT 30, LCP 25, CLS 25, FCP 10, Speed Index 10.

## Field data

- Check CrUX first (PageSpeed Insights field data, the CrUX API or dashboard). It covers only
  pages and origins with enough Chrome traffic.
- Add real-user monitoring with `web-vitals` v6, imported from `web-vitals/attribution` so each
  report names the element, resource or interaction responsible.
- Segment reports by `navigationType`: hard loads, back/forward cache restores and client-side
  navigations behave very differently.
- In client-routed apps (SvelteKit, SPAs), pass `reportSoftNavs: true`. Chrome detects soft
  navigations by default since Chrome 151.
- CrUX publishes soft-navigation LCP, INP and CLS as experimental and plans to include them in
  the main metrics from May 2027. Expect client-routed apps' numbers to move then.
- Only field data measures INP; a load trace contains no interactions.

## Representative lab runs

- Run against a production build (`vite build` then `vite preview`) or a deployed URL, never
  the dev server.
- Throttle CPU and network. An unthrottled trace on a fast laptop hides most problems.
- Record cold loads with the HTTP cache bypassed; record warm loads separately when caching is
  the question.
- Take the median of three or more runs, and compare only runs with the same machine and settings.

## Audit procedure with the Chrome DevTools MCP

As of chrome-devtools-mcp v1.13 (2026-11-11), every page-scoped tool needs `pageId`, which
`new_page` and `list_pages` return.

1. Open the production build or deployment with `new_page`.
2. Throttle with one `emulate` call (each call replaces all previous settings): `pageId`,
   `cpuThrottlingRate: 4`, `networkConditions: "Slow 4G"` and a phone-sized `viewport`. This
   approximates Lighthouse mobile.
3. Cold load: `performance_start_trace` with `pageId`, `reload: true`, `ignoreCache: true`,
   `autoStop: true`.
4. Read insights with `performance_analyze_insight` (`pageId`, `insightSetId`, `insightName`),
   using the names the trace result lists. Useful ones: `LCPBreakdown`, `LCPDiscovery`,
   `NetworkDependencyTree`, `RenderBlocking`, `ImageDelivery`, `FontDisplay`, `CLSCulprits`,
   `Cache`, `ThirdParties`, `ForcedReflow`, `DOMSize`, `DocumentLatency`.
5. Check `Cache-Control`, `Content-Encoding` and `Link` headers with `list_network_requests`
   (filtered by `resourceTypes`) and `get_network_request`.
6. For an interaction, start a trace without `reload`, interact, call `performance_stop_trace`
   and read `INPBreakdown`.
7. `lighthouse_audit` excludes the performance category; don't use it for performance.
8. Report each finding with its measured cost or estimated saving. Skip findings that save
   nothing measurable.

## Lighthouse caveats

- Lighthouse 13.6.0 (27 Oct 2026; DevTools from Chrome 159) changed its Lantern simulation and
  raises lab scores with no page change. Don't compare scores across that date.
- Unconfirmed: practitioners report that headless Lighthouse and PageSpeed Insights have no GPU,
  so WebGL renders on the CPU (SwiftShader) and counts as blocking time. Google doesn't document
  it. Reproduce with Chrome's `--disable-gpu`, not `--disable-webgl`, which hides the problem.
- An above-the-fold animation that never settles likely inflates Speed Index.

## Bundle size

- Measure bundle changes from the build output, comparing brotli or gzip sizes, never raw ones.
- For a breakdown, use `rollup-plugin-visualizer` or `vite-bundle-analyzer`. Their Vite 8
  (Rolldown) support is less mature; vite-bundle-analyzer marks it experimental.

## Sources

- [web.dev Web Vitals](https://web.dev/articles/vitals)
- [Lighthouse scoring](https://developer.chrome.com/docs/lighthouse/performance/performance-scoring)
  and [releases](https://github.com/GoogleChrome/lighthouse/releases)
- [CrUX release notes](https://developer.chrome.com/docs/crux/release-notes)
- [Soft navigations](https://developer.chrome.com/docs/web-platform/soft-navigations)
- [chrome-devtools-mcp tools](https://github.com/ChromeDevTools/chrome-devtools-mcp/blob/main/docs/tool-reference.md)
- [SvelteKit performance](https://svelte.dev/docs/kit/performance)
