# Navigation and bars

Last verified on iOS/iPadOS 27.2 with Xcode 27.2 (2026-11). Rules marked **Workaround** work
around a bug: each names the versions it was seen on, how to re-check it and when to remove it.
Re-check them on each iOS x.0 and x.y release.

## Structure

- Apple's default is `NavigationSplitView` everywhere: it collapses to a stack on iPhone.
- Decide "is the split view beside its detail?" above the `NavigationSplitView`
  (`horizontalSizeClass == .regular`, never `!= .compact`, since it can be nil) and pass it
  down. Inside the split view, the sidebar column reports a compact size class even on a wide
  iPad. Use a column's own size class only for that column's internal layout.
- When size classes select different hierarchies, keep selections, paths and loads above the
  branch, and carry the open item across. Everything inside a branch resets on each switch:
  iPad resizes, Stage Manager and iPhone Duo folds.
- Avoid putting a `NavigationSplitView` inside a `TabView`; Apple advises against nesting them.

## Stacks and identity

- Push with `NavigationLink(value:)` or `path.append` and `navigationDestination(for:)`, and give
  the stack a bound path. To pop everything when a selection changes, reset the path. A
  `navigationDestination(item:)` or `(isPresented:)` push isn't in the path: clear its binding.
- Reset a pushed screen with `.id` on the screen inside the `NavigationStack`, not on the stack.
  On a collapsed split view's detail stack on iPhone (iOS 27.0), `.id` on the stack made the new
  screen disappear right after it appeared, cancelling its tasks. Use `.id` on a whole stack
  only to reset everything deliberately, such as when the account that owns it changes.

## Titles

- Use the native `navigationTitle` for the title. Don't put custom views in the `.largeTitle`
  or `.principal` slots: they're measured late, aren't faded out on a pop, need a separate
  `.title` for the scrolled state, and break the collapsed bar with `.inlineLarge`
  (FB24528594, iOS 26.5).
- Custom `.subtitle` views are fine. On iPhone, don't put `navigationSubtitle` or a custom
  `.largeSubtitle` on pushed screens: they open collapsed (iOS 27.0–27.1).
- Display modes: `.large` for a stack's first screen on iPhone, `.inline` for pushed screens.
  On iPad at regular width, use `.inlineLarge` (Apple defaults sidebars to inline since
  iPadOS 26). Don't use `.inlineLarge` on a screen with a back button: UIKit turns it into
  `.always`.
- Choose leading or centred titles with `toolbarTitleAlignment(_:)` (iOS 27.2+). A large title
  truncates; it never wraps.

## Bars and scrolling

- Keep one scroll view under a bar that tracks scrolling (a `safeAreaBar`, a large title, a
  minimizing toolbar or tab bar) and change its content, not the scroll view. A new scroll view
  re-binds the bar's edge effect, which cut its glass animations short (iOS 27.0).
- Set `.scrollEdgeEffectStyle(.soft, for:)` explicitly for a soft edge: from the iOS 27 SDK,
  `automatic` resolves to hard under a `safeAreaBar`.
- Use `toolbarMinimizationBehavior` (iOS 27), not `toolbarMinimizeBehavior`, which iOS 27
  removed. Apple's `swiftui-whats-new-27` still shows the old name.
- To clear window controls on iPad, use `containerCornerOffset(_:sizeToFit:)` (iOS 26) instead
  of measuring them.

## Workarounds

**Collapsed split view loses the title** · Workaround · seen iOS 27.0–27.2 · re-checked
2026-11 · no FB yet
- A collapsed `NavigationSplitView` pushes every detail on one reused view controller. Opening
  another item within about 0.4 s of tapping back left the new screen without a title.
- Workaround: at compact width, show a plain `NavigationStack` with a path instead of the
  split view, chosen above both (see Structure).
- Remove when: a minimal repro keeps its title on the current iOS.

**Split view in a tab opens with a gap under iPad's floating tab bar** · Known bug · seen
iPadOS 26.4–27.2 · FB22645938
- On a tab's first appearance the tab bar's inset is applied twice; it fixes itself after the
  tab is shown again. Best avoided by not nesting (see Structure).
- Probing the split view with an introspection library hides the bug: measure from the window
  down.
- Re-check: open the tab on a fresh launch.

## Verifying

- Previews can't show bar behaviour: pushes, pops, collapsing titles or tab bars. Check bar
  changes in the running app, or in a debug screen or sample project that reproduces them.

## Sources

- Understanding the navigation stack: https://developer.apple.com/documentation/swiftui/understanding-the-navigation-stack
- WWDC22 10054, The SwiftUI cookbook for navigation: https://developer.apple.com/videos/play/wwdc2022/10054/
- `ToolbarItemPlacement.largeTitle`: https://developer.apple.com/documentation/swiftui/toolbaritemplacement/largetitle
- `UINavigationItem.LargeTitleDisplayMode.inline`: https://developer.apple.com/documentation/uikit/uinavigationitem/largetitledisplaymode-swift.enum/inline
- `containerCornerOffset(_:sizeToFit:)`: https://developer.apple.com/documentation/swiftui/view/containercorneroffset(_:sizetofit:)
- Forums: split view in a tab view (762803), custom large titles (811877)
- iOS & iPadOS 27 release notes (`toolbarMinimizationBehavior`, 177954148)
