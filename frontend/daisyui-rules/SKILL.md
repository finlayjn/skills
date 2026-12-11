---
name: daisyui-rules
description: "daisyUI 5 and Tailwind CSS 4 rules beyond daisyUI's official agent instructions: overriding and recolouring components, contrast, renamed v5 classes, class detection, modals, custom variants and version notes. Load whenever writing, editing or reviewing markup or CSS in a project that uses daisyUI, alongside daisyUI's official skill or plugin."
title: "daisyUI"
category: frontend
tags: ["daisyui", "tailwind", "css"]
globs: ["**/*.svelte", "**/*.html", "**/*.jsx", "**/*.tsx", "**/*.vue", "**/*.astro", "**/*.css"]
metadata:
  date: 2026-11-24
---

# daisyUI

This skill adds to daisyUI's official agent instructions (https://daisyui.com/llms.txt). Install
them as a skill (`npx skills add saadeghi/daisyui`) or as a Claude Code plugin
(`claude plugin marketplace add saadeghi/daisyui`, then `claude plugin install daisyui@daisyui`).
Load both. Where this skill is stricter or disagrees, follow this one. If the official
instructions aren't available, read llms.txt directly and say so.

The official instructions target daisyUI 5.7.x. This skill was checked against daisyUI 5.8.2 and
Tailwind CSS 4.3.5; rules marked with a version apply from that version on.

When you're unsure whether a rule applies, read the matching reference before writing code:

- `references/styling.md`: overriding components, colour and contrast, state attributes.
- `references/components.md`: renamed v5 classes, forms, modals.
- `references/tailwind.md`: class detection, stylesheets, custom variants, plugin config.
- `references/versions.md`: what changed in daisyUI 5.6 to 5.8 and Tailwind 4.3.

## Rules that always apply

1. **daisyUI components first.** Use raw Tailwind only where daisyUI has no equivalent, and say
   so in your reply when you do.
2. **Never use Tailwind's `!` important modifier.** daisyUI's components sit in a layer nested
   inside `utilities`, so a plain utility already wins. This overrides llms.txt's "last resort"
   advice.
3. **Recolour through daisyUI.** Change a component's colour with its colour modifiers or its
   CSS variables, not a raw `bg-*` or `text-*` utility, which also beats its hover, disabled and
   checked styles.
4. **Check contrast on every background.** Use the default variant unless asked (as llms.txt
   says), then check each variant against every surface it will sit on: `base-100`, `base-200`,
   zebra rows, coloured containers.
5. **Pair each colour with its `*-content` colour**, and never combine `dark:` with daisyUI's
   semantic colours, which already change with the theme.
6. **Only daisyUI 5 class names, written in full.** v4 names that were renamed fail silently,
   and Tailwind never generates a class name built by interpolation.
7. **ARIA state over state classes.** Use `aria-pressed`, `aria-current`, `aria-checked` and
   `aria-disabled="true"`, which daisyUI styles, instead of `btn-active`, `menu-active` or
   `btn-disabled`.
8. **One Tailwind entry stylesheet.** Component `<style>` blocks use `@reference` or CSS
   variables, never another `@import "tailwindcss"`.
