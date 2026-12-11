# Loading

## Images

- Size each image to about 2× its rendered CSS width, for high-density screens, and no larger.
- Give full-width and responsive images `srcset` and `sizes`, so phones download smaller files.
- Always set intrinsic `width` and `height` (or a CSS `aspect-ratio`), so the browser reserves
  the space before the image arrives.
- Serve AVIF first (Baseline since January 2024), and WebP for any image where it comes out
  smaller.
- Use `loading="lazy"` below the fold and on images swapped in later.
- Prefer a build-time image pipeline to hand-run encoders (SvelteKit: `@sveltejs/enhanced-img`).

## The LCP image

- Give it `fetchpriority="high"`. Use that on one or two images at most.
- Never `loading="lazy"`: it always delays LCP.
- Preload it only when it isn't in the server-rendered HTML (a CSS background, or an image
  inserted by JavaScript). An `<img>` in the HTML is already discovered early.
- A preload for a responsive image uses `imagesrcset` and `imagesizes` matching the `<img>`, plus
  `type="image/avif"` for an AVIF source. Without them the browser can fetch a second variant.

## Fonts

- Self-host fonts in WOFF2 only, subset to the scripts the page uses. Keep variable-weight
  ranges instead of several static weights.
- Preload only the one or two fonts used above the fold, with
  `<link rel="preload" as="font" type="font/woff2" crossorigin>`. A preload ignores
  `unicode-range`, so it always downloads. SvelteKit: see `sveltekit-cloudflare.md`.
- Choose `font-display` deliberately. `swap` shows text fastest but shifts it when the font
  arrives; `optional` never shifts but skips a font that arrives late.
- Remove the swap shift with a fallback `@font-face` over a local font, tuned with `size-adjust`,
  `ascent-override`, `descent-override` and `line-gap-override` to match the web font's metrics.
  List it right after the web font in `font-family`.

## CSS

- Inline small critical CSS so it doesn't block the first render. It makes the HTML larger and
  stops CSS caching across pages (SvelteKit: `inlineStyleThreshold`).
- Tailwind v4 scans every file that isn't gitignored or binary. Exclude large folders that aren't
  source, such as Markdown content, with `@source not "<path>"`.

## JavaScript off the critical path

- Load heavy widgets and charts that aren't needed at first paint with dynamic `import()`:
  from an `IntersectionObserver` below the fold, or on hover or focus for dialogs and panels.
- Reserve the widget's final size before it mounts, or the late mount shifts the page.
- Defer non-critical startup work until after the first render; long startup tasks delay the
  first interactions.

## Third-party scripts

- Audit every tag in a tag manager; remove the ones nobody reads.
- Load analytics, chat and marketing scripts after consent or when the page is idle, never as
  blocking scripts in `<head>`. Prefer server-side analytics where it gives the same data.
- Partytown can move some third-party scripts to a worker; test each one with it.

## Sources

- [web.dev Optimize LCP](https://web.dev/articles/optimize-lcp)
- [web.dev Preload responsive images](https://web.dev/articles/preload-responsive-images)
- [web.dev Font best practices](https://web.dev/articles/font-best-practices) and
  [CSS size-adjust](https://web.dev/articles/css-size-adjust)
- [web.dev Third-party JavaScript](https://web.dev/articles/optimizing-content-efficiency-loading-third-party-javascript)
- [SvelteKit images](https://svelte.dev/docs/kit/images) and
  [performance](https://svelte.dev/docs/kit/performance)
- [Tailwind: detecting classes](https://tailwindcss.com/docs/detecting-classes-in-source-files)
