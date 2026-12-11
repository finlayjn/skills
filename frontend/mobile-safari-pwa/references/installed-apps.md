# Installed (Home Screen) web apps

## Install

- iOS has no `beforeinstallprompt`. Users install with Share, then Add to Home Screen. Since
  iOS 26 every site added this way opens as a web app, with or without a manifest.
- Consider showing your own install hint, only in Safari and only when the app isn't already
  installed. Detect installed with `matchMedia('(display-mode: standalone)')` (iOS 12.2+) or
  `navigator.standalone`.

## Manifest

- Ship a full manifest even though iOS 26 doesn't require one: `name`, `short_name`, `id`,
  `start_url`, `scope`, `display: "standalone"` and `icons`. Add an `apple-touch-icon` for iOS
  before 26.
- iOS 26 uses manifest icons and accepts SVG and data-URL icons.
- Push and `Notification` have required a `display` other than `browser`.
- Icons, name and status-bar style are captured at install. Test a change by deleting the icon
  and adding it again.

## Storage

- An installed app doesn't share storage with Safari. Since iOS 17.2, cookies (and so a login)
  are copied at install; other storage isn't. Each install has its own store.
- Safari deletes script-writable storage after 7 days without use. An installed app has its own
  counter, so its data survives while the app is used.
- Call `navigator.storage.persist()`; its heuristics favour installed apps. Handle
  `QuotaExceededError` on every write that can grow.

## Service worker

- iOS has no Background Sync, Periodic Background Sync or Background Fetch. The worker runs only
  while the app is open or while it handles a push.
- Don't build offline queues that flush in the background. Flush on the next launch or on
  `visibilitychange`.
- Safari 27 supports static routing (`InstallEvent.addRoutes()`), so navigations can go to the
  network without starting the worker.
- Safari 27 unregisters a registration whose script has gone missing.

## Web Push and badges

- Web Push works only in an installed app (iOS 16.4+). `Notification` is undefined in a Safari
  tab, so feature-detect.
- Request permission only from a direct user gesture. Every push must show a notification.
- Prefer Declarative Web Push (iOS 18.4+): a payload with `"web_push": 8030` and a `notification`
  holding `title` and `navigate`. Safari shows it without running the service worker. Keep a
  service-worker `push` handler as the fallback for other browsers.
- Set the icon badge with `navigator.setAppBadge(count)`. A count of 0 clears it.

## Navigation

- There's no URL bar or back button. Give every screen an in-app back or close.
- Links outside the manifest `scope` open in an in-app browser sheet. OAuth and payment redirects
  break unless they return to a URL in scope.
- iOS kills backgrounded web apps freely. Restore the route and unsaved input on launch.

## Secure context and device APIs

- `navigator.share` and the async Clipboard API need a secure context, so they fail on
  `http://<LAN IP>` during development. Use HTTPS there.
- Both need a user gesture. Call `navigator.clipboard.writeText` directly in the gesture handler.
- Safari 27 allows `Secure` cookies on loopback; that doesn't make a LAN IP a secure context.
- Screen Wake Lock works in installed apps only from iOS 18.4.

## Sources

- [WebKit: Safari 26.0](https://webkit.org/blog/17333/webkit-features-in-safari-26-0/)
- [WebKit: Safari 27.0](https://webkit.org/blog/18325/webkit-features-for-safari-27-0/)
- [WebKit: Web Push for Web Apps](https://webkit.org/blog/13878/web-push-for-web-apps-on-ios-and-ipados/)
- [WebKit: Declarative Web Push](https://webkit.org/blog/16535/meet-declarative-web-push/)
- [WebKit: Storage Policy](https://webkit.org/blog/14403/updates-to-storage-policy/)
- [WebKit: ITP 7-day cap](https://webkit.org/blog/10218/full-third-party-cookie-blocking-and-more/)
- [OpenPWA: iOS by version](https://openpwa.net/reference/platforms/ios-by-version/)
- [MDN browser-compat-data](https://github.com/mdn/browser-compat-data): BeforeInstallPromptEvent, Notification, setAppBadge, wakeLock, Clipboard, PeriodicSyncManager
- [caniuse: Background Sync](https://caniuse.com/background-sync)
- [MDN: Navigator.share](https://developer.mozilla.org/en-US/docs/Web/API/Navigator/share)
- [web.dev Learn PWA](https://web.dev/learn/pwa/)
- [Red Eye Automation: the iOS web app dead band](https://redeyeautomations.com/notes/ios-pwa-dead-band)
