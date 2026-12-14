# Tooling

Written for Xcode 27.2. Apple's `xctrace` and `modernize-tests` skills cover reading traces and
migrating tests.

## Xcode MCP

- Build, test and check diagnostics only through the Xcode MCP (`BuildProject`, `GetBuildLog`,
  `XcodeRefreshCodeIssuesInFile`, `GetTestList`, `RunSomeTests`, `RunAllTests`). Never fall back to
  `xcodebuild` or `swift build` from the shell without asking.
- The MCP's bridge (`mcpbridge`) connects to one Xcode at a time, in one of two modes, and its
  tools differ between them. If the project is open in Xcode but the MCP lists nothing, or only
  `XcodeListWorkspaces` exists, the bridge is on the headless service (seen on 27.2): say so and
  ask which mode the person wants. After a mode change the MCP must be reconnected, and Xcode may
  ask the person to allow the agent again; until then, tools fail to load.
  - **Xcode window** (headless off, the default): the bridge drives the person's open Xcode.
    Before the first build, call `XcodeListWindows` and pass the current repo's
    `tabIdentifier` to every tool (the tool schemas may still name `workspaceIdentifier`). If the
    MCP tools are missing or no window shows the project, ask the person to open it; don't open
    one yourself. The person and you share one active scheme, run destination and test
    plan: before each build or test run, read them (`XcodeListSchemes`,
    `XcodeListRunDestinations`, `XcodeListTestPlans`). If any changed since your last build, stop
    and ask; don't switch back: the person may want another environment, and a switch means a
    cold build. On your first build, say which ones you used.
  - **Headless** (`sudo xcrun mcp-server enable`, a preview in Xcode 27): the bridge talks to a
    background Xcode with no window, which suits worktrees or work while Xcode is closed. Check
    `XcodeListWorkspaces`; otherwise open the project yourself with `XcodeOpenWorkspace` (only
    folders the person permitted, see `xcrun mcp-server status`) and pass its
    `workspaceIdentifier` to every tool. Select the scheme the repo's docs name for agents, and
    close the workspace when done. It indexes the project a second time, and it builds into the same DerivedData as
    the person's Xcode: a simulator build in another configuration deletes the other side's
    simulator products, so the next build on either side is slow (device builds aren't affected).
    Ask before a long build when the person may be building too.
- Treat editor (SourceKit-LSP) diagnostics as hints. When they disagree with the MCP's per-file
  check or a fresh build, trust Xcode, and don't "fix" an error only the editor reports.
- If `XcodeRefreshCodeIssuesInFile` times out or errors (large files), build and read
  `GetBuildLog` filtered to the file. Read the log right after the build: preview, snippet, test
  and run builds replace it.

## Gates for a Swift change

1. `BuildProject` succeeds, and `GetBuildLog` shows no warnings in the files you changed. An
   incremental build only reports what it recompiled; don't clean the build folder without asking.
2. Unit tests pass: `RunSomeTests` for the area while iterating, then `RunAllTests` on the active
   test plan.
3. `xcrun swift-format lint --strict --recursive --parallel <source folders>` exits 0.

## Projects

- On Xcode 27.2+, new projects use the JSON project format (`project.xcproj`, the default) and
  synchronized folders. Convert an existing project (File inspector) only after checking that
  every developer and CI machine runs Xcode 27 and nothing in the pipeline edits
  `project.pbxproj` (CocoaPods, fastlane, project generators). Convert in its own commit.
- In a synchronized folder, just create the file; it joins the folder's targets. Don't edit the
  project file to add it.
- Change settings with the MCP's tools where one exists (`UpdateTargetBuildSetting`,
  `AddEntitlement`, `AddInfoPlist`). Otherwise edit `project.xcproj` as text after reading
  Apple's docs on the format (`DocumentationSearch`). It allows trailing commas, so `jq` and
  strict JSON parsers can't rewrite it.

## Compiler

- "Unable to type-check this expression in reasonable time" often hides a real error. First look
  for anything just renamed or removed (search the old name, optional chains included),
  argument labels and mixed literal types, or comment out half the body until the real
  diagnostic shows. Then, if it persists, extract subviews, split the expression into `let`s and
  add type annotations.
- To find slow expressions, add `-Xfrontend -warn-long-expression-type-checking=<ms>` to a debug
  configuration while investigating; don't commit it unless asked.
- With `MemberImportVisibility` on (SE-0444, Swift 6.1+, opt-in, expected to become a future
  language mode's default), a file can only use another module's extension members if it imports
  that module itself. Fix "not available due to missing import of defining module" by adding the
  import to that file, never with `@_exported import`. Turn it on for new projects.

## Profiling and memory

- Follow Apple's `xctrace` skill. Read traces with `xctrace show`; use `xctrace export --xpath`
  only for raw rows a script needs.
- Record by launching (`xctrace record --template Allocations --launch -- <App.app>`), not
  `--attach`, which misses earlier allocations and their backtraces. Recording launches the app:
  ask first, or let the person record (Product > Profile) and read their `.trace`.
- Don't call a memory fix done until the measurement that found the problem shows it gone; say
  it's unverified otherwise. The Leaks instrument finds only unreachable memory: confirm growth
  and abandoned objects with Allocations' Mark Generation or a memory graph.

## Sources

- Giving external agents access to Xcode: https://developer.apple.com/documentation/xcode/giving-external-agents-access-to-xcode
- Xcode 27.2 and 27.3 release notes: https://developer.apple.com/documentation/xcode-release-notes
- SE-0444, Member import visibility: https://github.com/swiftlang/swift-evolution/blob/main/proposals/0444-member-import-visibility.md
- Apple's `xctrace` skill (exported from Xcode 27.2)
