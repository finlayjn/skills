# SvelteKit and Cloudflare

## SvelteKit: navigation and data

- Keep `data-sveltekit-preload-data="hover"` as the default. Use `"tap"` on links to fast-changing
  data, such as live prices, so the preloaded data isn't stale on arrival.
- Add `data-sveltekit-preload-code="viewport"` to marketing and navigation links, so their code
  is ready before the click.
- Avoid waterfalls: start independent requests together, don't `await parent()` before
  unrelated fetches, and chain dependent backend calls in a server `load`, not from the browser.
- Stream non-essential data by returning an unawaited promise from a server `load`. Promises from
  universal loads (`+page.ts`) aren't streamed during SSR.
- Prerender pages that are the same for every visitor (`export const prerender = true`), so
  they're served as static assets. Hooks don't run per request for them, so don't prerender when
  the CSP uses per-request nonces (`csp.mode: 'nonce'`, or a CSP set in a hook): a static page
  can't carry one. `csp.mode: 'auto'` uses hashes on prerendered pages instead. Otherwise, cache
  the dynamic response with headers.

## SvelteKit: images and fonts

- Use `@sveltejs/enhanced-img` for images in the repo: add `enhancedImages()` before `sveltekit()`
  in the Vite plugins and write `<enhanced:img src="./hero.jpg" alt="…" />`. It generates AVIF
  and WebP, `srcset`, intrinsic `width` and `height`, and strips EXIF at build time.
- Give large enhanced images a `sizes` attribute, without `em` or `rem` if the page changes the
  root font size. Serve user-uploaded or CMS images through an image CDN or Cloudflare Images.
- Preload a font in `static/` with a `<link rel="preload">` in `src/app.html`.
- Preload a font imported through Vite (hashed) with the `preload` filter of `resolve` in
  `handle`, which by default preloads only JavaScript and CSS:
  `preload: ({ type, path }) => type === 'js' || type === 'css' || path.includes('/inter-latin')`.

## SvelteKit: CSS and lazy components

- `inlineStyleThreshold` inlines each CSS file the page needs that is smaller than the threshold.
  The limit applies per file, not to the merged total. A file above it silently falls back to a
  `<link>`, so check the built HTML when CSS grows.
- `{#await import('./Heavy.svelte') then { default: Heavy }}` renders only its pending branch
  during SSR. Use it only for UI that isn't visible at load (dialogs, panels, drawers); on
  visible content it shifts the layout and delays LCP.

## SvelteKit 3: Link header preloads and Early Hints

- SvelteKit 3 always uses `modulepreload` (`output.preloadStrategy` is gone). Its
  `output.linkHeaderPreload: true` (default `false`) also sends preloads as an HTTP `Link`
  header. On Cloudflare with Early Hints turned on (Speed, Settings, Content Optimization; all
  plans; HTTP/2 and HTTP/3 only), those headers become 103 responses sent before the HTML.

## Cloudflare Workers: caching

- Workers Static Assets sends `Cache-Control: public, max-age=0, must-revalidate` by default, so
  browsers revalidate every asset on every visit. `@sveltejs/adapter-cloudflare` adds
  `public, immutable, max-age=31536000` only for `/_app/immutable/*`, so files in `static/`,
  including preloaded fonts and hero images, keep that default.
- Prefer importing such assets through Vite, so they're hashed and immutable. Otherwise add a
  `_headers` rule (a `/fonts/*` line, then an indented
  `Cache-Control: public, max-age=31536000, immutable`) and rename a file when it changes. With
  adapter-cloudflare, `_headers` goes in the project root, not `static/`.
- A `_headers` rule replaces the default header. A later rule that matches the same path joins
  its value to an earlier rule's with a comma; detach the earlier one first with `! Cache-Control`.
- `_headers` doesn't apply to responses the Worker generates (SSR pages, endpoints). Set their
  headers with `setHeaders` in a `load` or in `handle`.

## Cloudflare: other delivery features

- Speed Brain (Speculation Rules prefetch, on by default on Free) doesn't prefetch routes that
  run a Worker and serves only cache-eligible content, so it does nothing for SSR SvelteKit
  routes. Rely on SvelteKit's link preloading.
- Cloudflare compresses responses itself (Zstandard by default on Free, Brotli on Pro and
  Business); see [compression](https://developers.cloudflare.com/speed/optimization/content/compression/).

## Sources

- SvelteKit: [performance](https://svelte.dev/docs/kit/performance),
  [link options](https://svelte.dev/docs/kit/link-options), [load](https://svelte.dev/docs/kit/load),
  [images](https://svelte.dev/docs/kit/images), [configuration](https://svelte.dev/docs/kit/configuration),
  [migrating to 3](https://svelte.dev/docs/kit/migrating-to-sveltekit-3)
- [Svelte {#await}](https://svelte.dev/docs/svelte/await)
- Cloudflare: [static assets headers](https://developers.cloudflare.com/workers/static-assets/headers/),
  [Early Hints](https://developers.cloudflare.com/cache/advanced-configuration/early-hints/),
  [Speed Brain](https://developers.cloudflare.com/speed/optimization/content/speed-brain/)
