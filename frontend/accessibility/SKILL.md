---
name: accessibility
description: "Accessibility rules for web apps, targeting WCAG 2.2 AA with WAI-ARIA Authoring Practices for widgets: semantics and names, keyboard and focus, dialogs and widget patterns, forms, live updates, contrast, target size, motion, zoom and testing. Framework-agnostic, with Svelte and SvelteKit notes. Load whenever writing, editing or reviewing UI markup, styles or interaction code."
title: "Accessibility"
category: frontend
tags: ["accessibility", "a11y", "wcag", "aria", "svelte", "sveltekit"]
globs: ["**/*.svelte", "**/*.html", "**/*.tsx", "**/*.jsx", "**/*.vue", "**/*.css"]
metadata:
  date: 2026-11-24
---

# Accessibility

The target is WCAG 2.2 AA, with widgets following the WAI-ARIA Authoring Practices (APG).
Rules beyond AA say so. Notes marked Svelte or SvelteKit apply only there. Native `<dialog>`
mechanics are in the `web-ui` skill and daisyUI specifics in the `daisyui-rules` skill.

When you're unsure whether a rule applies, read the matching reference before writing code:

- `references/semantics.md`: page structure, titles, names, ARIA, tables, charts.
- `references/keyboard-and-focus.md`: focus indicators, scrollable regions, keeping focus,
  focus after navigation.
- `references/widgets.md`: dialogs, tabs, menus, tooltips, dragging.
- `references/forms-and-feedback.md`: labels, errors, loading, live regions, toasts.
- `references/visual.md`: contrast, target size, motion, zoom and reflow.
- `references/testing.md`: what Svelte and SvelteKit cover, automated and manual checks.

## Rules that always apply

1. **Native elements first.** Anything that navigates is an `<a href>`, anything that acts is a
   `<button>`. Use ARIA only where no native element fits, and then follow the APG pattern in
   full, keyboard included. CSS-only component libraries supply no semantics or keys.
2. **Every control and image has a name.** Icon-only controls get `sr-only` text or
   `aria-label`, never just `title`. A name contains the visible label, ideally at its start.
3. **Meaning never rests on colour, icons or position alone.** Pair them with text. Text needs
   4.5:1 contrast, and control edges, focus rings and meaningful icons 3:1, measured against the
   actual background in every theme.
4. **Focus is always visible and never lost.** Don't remove an outline without a 3:1
   replacement. A focused control that becomes `disabled` or is removed drops focus to
   `<body>`: use `aria-disabled` with a guarded handler, or move focus to a replacement.
5. **Everything works from the keyboard and with a single pointer.** No positive `tabindex`.
   Scrollers without controls take focus. Anything dragged has a button or key alternative.
6. **Esc closes a modal dialog, even while its request runs.** Closing doesn't cancel the
   request: show the result outside the dialog and keep the submit control `aria-disabled` so
   it can't send twice.
7. **Changes are announced.** Each page has a unique `<title>`, and a client-side route change
   announces it and moves focus sensibly. Status messages go through a live region that stays
   mounted.
8. **Compiler warnings are a floor.** Run axe in CI, and check by keyboard, at 200% zoom and
   320px width, and with a screen reader before calling UI done.
