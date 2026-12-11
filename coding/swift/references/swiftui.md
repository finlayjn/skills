# SwiftUI

Rules Apple's skills and `swiftui-pro` don't cover. Read them first for data flow, identity,
structure, environment, deprecated APIs and the accessibility basics.

## Charts

- Apple's `ForEach` identity rules apply to chart content too: never a new `UUID` per update.
  Key series by name and points by x value within a series (series and x when one `ForEach`
  holds several series). Rebuilt ids make Swift Charts keep every old mark alive.
- For long, uniformly styled series, use the vectorized plots (`LinePlot`, `AreaPlot`,
  `PointPlot`, `BarPlot`…, iOS 18+). Use marks with `ForEach` for few points, per-point styling
  or `zIndex`. Feed plots stored properties and key-path modifiers, key-path modifiers first.
- Leave effects that are switched off out of the chart entirely: a clear or zero-radius
  `.shadow` still renders once per mark.
- Draw at most about one point per point of plot width. Downsample with min/max per bucket so
  spikes survive; averaging hides them.

## Lists and live rows

- Apply `listRowBackground`, `listRowInsets`, `listRowSeparator` and `swipeActions` outside
  `.equatable()`: `List` reads them only from the row view it's handed.
- Don't add `.equatable()` by default; SwiftUI already compares view inputs. Use it for a
  measured problem: rows that take closures, a cheap key that can stand in for a large payload,
  or a plain-value view whose `==` must run. Never let `==` ignore something the row displays.
- Subscribe live data once, at list level, for the visible items plus a margin, never per row
  in `onAppear`/`onDisappear` (lazy containers prefetch rows that never appear). On iOS 18+, use
  `onScrollTargetVisibilityChange(idType:threshold:)` on the `ScrollView` with
  `.scrollTargetLayout()` on the lazy stack. Keep the visible set where the list's body doesn't
  read it, and debounce changes. Whether this works inside `List` is unverified.

## Layout stability

- Data that arrives after a screen appears must not move the layout:
  - give images a fixed frame while they load;
  - keep a line of figures to one line;
  - use placeholders the size of the real content (`.redacted(reason: .placeholder)` over sample
    values) rather than adding a view when the data arrives.
- Use `.monospacedDigit()` on numbers that change in place, unless the project's conventions or
  the request say otherwise. Check that custom fonts have tabular figures.
  `.contentTransition(.numericText(value:))` only animates the digits; it doesn't keep the width.
- At accessibility text sizes, switch layout (`ViewThatFits`, `dynamicTypeSize.isAccessibilitySize`)
  instead of shrinking text with `minimumScaleFactor`.

## Animation

- An animation applies to everything that changes in the same update, including a view's move
  into place. A repeating animation that catches a layout change loops the move too, so the view
  swings between its old and new positions. So a repeating animation must reach only the
  visual properties it loops:
  - SF Symbols: `symbolEffect(…, options: .repeating, isActive:)` (iOS 17).
  - Any view: `keyframeAnimator(initialValue:repeating:)` (iOS 17), or a scoped
    `animation(_:body:)` (iOS 17) around render-only modifiers (`opacity`, `scaleEffect`,
    `rotationEffect`, `offset`). Not yet verified on a device; check the result.
  - Values that follow time: `TimelineView(.animation)`, with a small view.
- Never loop with `withAnimation(.repeatForever…)`, `.animation(.repeatForever…, value:)` or
  `phaseAnimator`, and never start a loop from `onAppear`. Never loop layout properties
  (`frame`, `padding`).
- Toggle `ToolbarItem.hidden(_:)` (iOS 26.4+, Xcode 27.2+) rather than inserting a toolbar item.
  Never insert one inside `withAnimation`: it flies in from the bar's corner.

## Reacting to changes

- In a view, use `onChange(of:)` for synchronous side effects and `.task(id:)` for async work
  that should restart when its input changes. Never a self-re-arming `withObservationTracking`
  loop. Outside views, use `Observations` (see `concurrency.md`).
- When a value is read only to trigger a reaction and the body is expensive, move the
  `onChange` or `.task(id:)` into a small `ViewModifier`.

## Controls

- Stay on SwiftUI's controls. Don't wrap a UIKit control in a representable to change its
  behaviour; use a representable only for what SwiftUI can't do. Small tweaks through an
  introspection library the project already uses are fine.
- When a redraw cuts a control's animation short: keep the control's identity stable, isolate
  it in a small view with comparable inputs, keep its selection in local `@State`, and commit it
  to the model after the animation (debounce with `.task(id:)` and `Task.sleep`).

## Design system

- Look for the project's design system first: style modifiers, tokens, colour assets,
  components, and what its docs say. Use it instead of system fonts, colours and ad-hoc values.
  Ask before adding a token, style or component. Without one, follow `swiftui-pro`.
- Text styles must scale with Dynamic Type: build custom fonts with
  `Font.custom(_:size:relativeTo:)`, never `Font.system(size:)` or `fixedSize:`.

## Previews

- Give every view a `#Preview` with sample data. Models provide static samples
  (`static let sample`). Previews never touch the network: inject a sample source.
- Share sample environments with a `PreviewModifier` trait (iOS 18). Use `@Previewable @State`
  for bindings, and `#Preview(arguments:)` (iOS 26+, Xcode 27) to show loading, empty, failed
  and loaded states.
- Ask first when a preview would need a new seam for a dependency, a large sample graph or a
  refactor; say what it would take.
- Write previews; don't render them to judge the UI unless asked.

## Accessibility

Beyond `swiftui-pro`'s accessibility rules:

- Mark live values `.accessibilityAddTraits(.updatesFrequently)`. Announce only discrete events
  the user must hear (a fill, a warning) with `AccessibilityNotification.Announcement`
  (iOS 17), never ticks.
- Combine a row into one element (`.accessibilityElement(children: .combine)`) with a spoken
  summary, and move secondary figures into `accessibilityCustomContent`. Spell out
  abbreviations, signs and directions ("down 2.3 percent").
- Charts: keep Swift Charts' built-in support. Label marks with formatted values, hide
  decorative marks, add `accessibilityChartDescriptor` for a title and summary, and group long
  series by interval rather than exposing every point.
- Give custom controls `accessibilityRepresentation` with the matching standard control, or
  `accessibilityAdjustableAction` for steppers. Hide decorative live indicators.

## Sources

- WWDC24 10155, Swift Charts: Vectorized and function plots: https://developer.apple.com/videos/play/wwdc2024/10155/
- WWDC23 10156, Explore SwiftUI animation: https://developer.apple.com/videos/play/wwdc2023/10156/
- WWDC26 321 (lazy containers and `onAppear`): https://developer.apple.com/videos/play/wwdc2026/321/
- WWDC21 10122, Bring accessibility to charts: https://developer.apple.com/videos/play/wwdc2021/10122/
- View equality: https://chris.eidhof.nl/note/swiftui-view-equality/
- SDK docs: `geometryGroup`, `keyframeAnimator`, `RedactionReasons.placeholder`,
  `monospacedDigit`, `Font.custom(_:size:relativeTo:)`, `onScrollTargetVisibilityChange`
