# Runtime

## Interactions (INP)

- Keep event handlers minimal: apply the next frame's visual change, then do the rest later.
- Break long work into chunks and yield between them. `scheduler.yield()` isn't in Safari yet, so
  feature-detect it and fall back to `setTimeout(resolve, 0)`.
- Avoid layout reads straight after DOM writes in a handler; they force synchronous layout.
- For high-frequency streams (WebSocket prices, telemetry), buffer incoming messages and apply
  the latest state once per animation frame, not once per message.
- Svelte reactivity costs, such as `$state.raw` for large data, are in the `svelte` skill.

## Large DOMs

- Use `content-visibility: auto` with `contain-intrinsic-size: auto <height>` on long
  off-screen sections, so the browser skips their rendering until they scroll near. Baseline
  since Safari 18 (September 2024).
- Virtualise lists and tables long enough to slow rendering, so only visible rows exist.

## Animation and per-frame loops

- Animate only `transform` and `opacity`, which the compositor runs. Anything else (`left` and
  `right`, sizes, `border-radius`, masks, `background-position`) repaints or lays out on the
  main thread every frame, competing with whatever mounts meanwhile. A view transition group's
  size animation counts: WebKit runs it on the main thread. On iPhones that's the display rate
  at best and 30 fps in Low Power Mode (Safari 27.2).
- Never call `getBoundingClientRect()` or other layout reads inside a per-frame loop. Measure
  once, and again on resize.
- Precompute constants and cache strings such as style values outside the loop.
- Pause loops when their element is off-screen (`IntersectionObserver`) or the tab is hidden
  (`visibilitychange`).
- Gate non-essential motion on `prefers-reduced-motion: reduce`, in CSS and in script.

## Canvas and WebGL

- Run heavy canvas or WebGL rendering in a worker with OffscreenCanvas
  (`canvas.transferControlToOffscreen()`). It's Baseline widely available since March 2023.
  The rendering then adds nothing to the main thread, so nothing to TBT.
- Keep the renderer in one module that the worker hosts, with a small caller that transfers the
  canvas and forwards resize and visibility. A main-thread fallback is only a robustness path.
- Create the worker in the form Vite bundles:
  `new Worker(new URL('./scene.worker.ts', import.meta.url), { type: 'module' })`.
- Optionally, detect a software renderer (SwiftShader, llvmpipe) through
  `WEBGL_debug_renderer_info` and show a static frame instead. This also helps real users on weak
  or virtualised GPUs.

## Back/forward cache

- Keep pages eligible for the back/forward cache, so back and forward navigations restore
  instantly. Check a page in DevTools under Application, Back/forward cache.
- Never add `unload` handlers. Chrome is deprecating `unload`; use `pagehide` or
  `visibilitychange`.
- Since Chrome 149, open WebSockets no longer block the cache: Chrome closes them when the page
  enters it. Reconnect in a `pageshow` listener when `event.persisted` is true, and refresh any
  live data that went stale.
- Send `Cache-Control: no-store` only on HTML that is genuinely sensitive. Chrome has admitted
  some `no-store` pages since 2025, but only under conditions.

## Sources

- [web.dev Optimize INP](https://web.dev/articles/optimize-inp)
- [MDN scheduler.yield](https://developer.mozilla.org/en-US/docs/Web/API/Scheduler/yield)
- [web.dev content-visibility](https://web.dev/articles/content-visibility)
- [MDN OffscreenCanvas](https://developer.mozilla.org/en-US/docs/Web/API/OffscreenCanvas)
- [web.dev bfcache](https://web.dev/articles/bfcache) and
  [Chrome 149 release notes](https://developer.chrome.com/release-notes/149)
