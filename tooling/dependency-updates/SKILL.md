---
name: dependency-updates
description: "Keeping a project's dependencies current: research every outdated, unused, deprecated or vulnerable dependency, report them in fixed categories, wait for approval, then implement and verify the approved updates group by group. Any ecosystem (npm, pnpm, Yarn, SwiftPM, Python, Cargo, Go). Load when asked to update, upgrade, audit or triage a project's dependencies."
title: "Dependency updates"
category: tooling
tags: ["dependencies", "npm", "swiftpm", "upgrades", "security"]
metadata:
  date: 2026-12-15
---

# Dependency updates

The goal is to stay on the latest versions, majors included: falling several majors behind costs
far more later than triaging breaking changes as they come. Research everything, report it in the
categories below, and change nothing until the person approves. Commands for each ecosystem are
in [references/ecosystems.md](references/ecosystems.md).

## 1. Before researching

- Start from a clean, up-to-date default branch, and work on a branch named like
  `chore/deps-<yyyy-mm-dd>`, or whatever the repo's branch conventions call for.
- Record a baseline: run the project's checks (lint, type check, tests, build) before changing
  anything, so failures that were already there aren't blamed on an update.
- Read what constrains versions:
  - the runtime and toolchain the project declares (`engines`, `.nvmrc`, `swift-tools-version`,
    `requires-python`, `rust-version`, the `go` directive) and the versions CI uses;
  - overrides, exact pins, resolutions, patches, and flags that loosen peer checks;
  - tool versions pinned in a second place that must move together (a CLI pinned in
    the manifest and again in the CI config);
  - the repo's docs and agent instructions, for version notes and deliberate pins.
- Check the issue tracker for existing upgrade issues; link them instead of filing duplicates.

## 2. Research (read-only)

- List what's outdated (current, wanted within the range, latest), the direct dependency tree,
  and security advisories.
- For each candidate, read its metadata: available versions, peer requirements, required runtime,
  deprecation notice, publish dates, repository.
- For every major update, and every minor of a 0.x package (semver treats those as breaking),
  read the release notes and migration guides for **each** version between ours and the latest,
  not only the last. Then search the code for the affected APIs to size the work, and note
  official codemods or migration commands.
- Check peers both ways: what the new version requires, and which of our other dependencies cap
  it.
- Find packages that must move together and plan them as one group: a framework and its build
  plugin (Svelte, SvelteKit and `@sveltejs/vite-plugin-svelte`; React and its types), a linter
  and its plugins, a CSS framework and its component library, a Swift package and the packages
  that pin it.
- **Unused dependencies:** start from a detector, then confirm each by hand. Plugins referenced
  only in config, CLIs used in scripts or CI, type packages, and dependencies required as peers
  show up as false positives.
- **Health:** deprecation notices, last release date, an archived or read-only repository, open
  advisories, and maintainer notices pointing to a successor.

## 3. The report

One table per category; leave empty ones out. Each row gives the package, current → latest, and
one line of evidence or reasoning.

1. **Safe now:** patch and minor updates (not 0.x minors) whose release notes don't touch our
   usage, plus lockfile-only updates of transitive dependencies within their ranges.
2. **Majors we can do:** what breaks, what in our code changes (files or call sites), the
   migration guide, the effort (S, M or L), and the group it moves with.
3. **Majors that are blocked:** the blocker, either a peer that doesn't support the new version
   yet and can't be updated either, or a refactor the update needs. Say what would unblock it,
   and propose an issue for each.
4. **No longer needed:** the evidence that nothing uses it.
5. **Needs replacing:** deprecated, abandoned, or with a severe vulnerability and no fixed
   version. Recommend a replacement and give the effort.
6. **Security:** advisories, which rows above fix them, and what's left (transitive, with no fix
   upstream). Forcing a transitive version (an override or resolution) is a stopgap: propose it
   only with the condition for removing it.
7. **Pins and workarounds to revisit:** overrides, exact pins, loosened peer checks, patches, and
   polyfills the runtime now covers (`node-fetch`, `uuid` where `crypto.randomUUID` exists). For
   each, whether it's still needed.
8. **Toolchain:** the runtime, package manager, compiler and CI images, when they're behind or an
   update above needs them.
9. **Housekeeping:** packages in the wrong section (runtime vs development), several copies of
   one package in the tree worth deduplicating, and prereleases with a stable release out.

End with a proposed order (safe updates first, then each major group, removals, replacements) and
the decisions the person needs to make. Then stop and wait for approval.

## 4. Implementing the approved updates

Work one group at a time, in the approved order:

1. Update with explicit versions, so the manifest's ranges move as well as the lockfile.
2. Run the official codemod if there is one, then go through each migration guide's checklist
   against our code.
3. Read the lockfile diff for unexpected major changes in transitive dependencies.
4. Run the checks and fix what broke, including new deprecation warnings.

- Never force past a peer conflict, loosen peer checks, run an audit's forced fix, or delete the
  lockfile to regenerate it, unless the person agrees. A conflict is a finding to report, not
  something to silence.
- Keep versions pinned in two places in step.
- After the last group, install from the lockfile on a clean tree and run every check again.
- **Commits** follow the person's or the repo's conventions. Otherwise, one commit per group, so
  each can be reviewed and reverted on its own; a small update can be a single commit.

## 5. Verifying and handing over

- Re-read each migration guide's behaviour changes against the final diff. List what only a
  person can confirm (rendering, timing, a flow the tests don't cover), and say exactly where to
  look.
- Update whatever names the old versions: version notes in the repo's docs and agent
  instructions, and skills whose version-specific rules the update changes.
- Say when a running dev server or simulator build needs a restart.
- Close or update the existing upgrade issues, and propose issues for what stayed blocked.

## Rules that always apply

1. **Report first, change nothing until approved.**
2. **Latest is the target, majors included.** Blocked updates get a named blocker and an issue,
   not silence.
3. **Read every release note between our version and the latest**, not only the newest.
4. **0.x minors are breaking.** Treat them like majors.
5. **Move coupled packages together**, as one group.
6. **Never silence a peer conflict** with forced installs, loosened peer checks or a regenerated
   lockfile without agreement.
7. **Confirm "unused" by hand.** Detectors miss config, scripts, CI and peers.
8. **Every group ends with the checks passing**, and the whole set ends with a clean install and
   one more full run.
