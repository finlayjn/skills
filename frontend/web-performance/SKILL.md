---
name: web-performance
description: "Web performance for loading and interaction: Core Web Vitals in the field and the lab, a throttled audit procedure with the Chrome DevTools MCP, images, fonts, CSS, lazy-loaded JavaScript, third-party scripts, INP, animation and canvas work, back/forward cache, with SvelteKit and Cloudflare Workers specifics. Load when auditing or improving page speed, Lighthouse or PageSpeed scores, LCP, INP or CLS, or when adding images, fonts, heavy widgets, animations or caching headers."
title: "Web performance"
category: frontend
tags: ["performance", "core-web-vitals", "lighthouse", "sveltekit", "cloudflare"]
globs: ["**/*.svelte", "**/app.html", "**/*.css", "**/vite.config.*", "**/svelte.config.*", "**/hooks.server.*", "**/_headers", "**/wrangler.*"]
metadata:
  date: 2026-11-24
---

# Web performance

Rules for pages that load and respond fast on real phones. The target is field Core Web Vitals
at p75 (LCP 2.5 s, INP 200 ms, CLS 0.1 or less); lab scores are a diagnostic. SvelteKit and
Cloudflare specifics are marked. Svelte reactivity costs (`$state.raw`, effects) are in the
`svelte` skill.

When you're unsure whether a rule applies, read the matching reference before changing code:

- `references/measuring.md`: audit procedure, field data, lab runs, Lighthouse, bundle sizes.
- `references/loading.md`: images, the LCP image, fonts, CSS, lazy JavaScript, third parties.
- `references/runtime.md`: INP, streamed updates, large DOMs, animation and canvas work,
  back/forward cache.
- `references/sveltekit-cloudflare.md`: SvelteKit preloading, loads, prerendering, images and
  fonts, `inlineStyleThreshold`, Cloudflare caching headers, Early Hints, Speed Brain.

## Rules that always apply

1. **Measure before and after.** Use field data (CrUX, `web-vitals` v6) alongside throttled lab
   runs of a production build with the cache bypassed. Never judge from dev mode or an
   unthrottled trace.
2. **The LCP image loads first.** It gets `fetchpriority="high"` and never `loading="lazy"`. Add
   a preload only when it isn't in the server-rendered HTML.
3. **Images are sized for the slot.** About 2× the display width, with `srcset` and `sizes`,
   intrinsic `width` and `height`, AVIF first and WebP when smaller, `loading="lazy"` below the
   fold.
4. **Fonts don't shift the page.** WOFF2, subset, only the one or two critical fonts preloaded,
   and `font-display` with fallback metric overrides so the swap doesn't move text.
5. **Late content reserves its space.** Lazy-loaded widgets, ads, embeds and images keep their
   final size from the first paint.
6. **The main thread stays free.** Heavy JavaScript loads on demand, third-party scripts load
   late, long work yields, and heavy canvas work runs in an OffscreenCanvas worker.
7. **Per-frame code reads no layout** and applies at most one update per frame, pauses when
   off-screen or hidden, and respects `prefers-reduced-motion`.
8. **Every static asset has a long cache.** Hashed assets are immutable. On Cloudflare Workers,
   unhashed files in `static/` default to `max-age=0`: import them through Vite or set
   `_headers` rules.
