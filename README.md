# Skills

Agent skills for Svelte, Swift, web frontends and keeping dependencies current. The language and
framework skills add rules on top of the official skill or plugin for their framework, and say
which one to load alongside it.

## Install

With the [skills CLI](https://github.com/vercel-labs/skills):

```sh
npx skills add finlayjn/skills -s svelte
```

Or clone the repo and link the folders you want into your agent's skills folder (for Claude Code,
`~/.claude/skills/<name>`).

## Coding

- [svelte](coding/svelte/SKILL.md): Svelte 5 and SvelteKit 3 rules beyond the official Svelte plugin: effects, attachments, reactive collections, external streams, shared state, remote functions and loads.
- [swift](coding/swift/SKILL.md): Swift 6 and SwiftUI rules beyond Apple's Xcode skills and `swiftui-pro`: concurrency under MainActor default isolation, models, money, data states, logging, secrets, charts, live lists, animation, previews, accessibility and navigation.

## Frontend

- [accessibility](frontend/accessibility/SKILL.md): WCAG 2.2 AA rules for web apps: semantics, keyboard and focus, widget patterns, forms, live updates and testing.
- [daisyui-rules](frontend/daisyui-rules/SKILL.md): daisyUI 5 and Tailwind 4 rules beyond daisyUI's official instructions: overrides, colour, renamed classes, modals and custom variants.
- [layerchart](frontend/layerchart/SKILL.md): LayerChart 2 rules for Svelte: feeding data, animation, large and streaming series, rendering layers and bundle size.
- [mobile-safari-pwa](frontend/mobile-safari-pwa/SKILL.md): iOS Safari and installed web app behaviour: toolbar tinting, safe areas, viewport and keyboard, manifest, storage, service workers and Web Push.
- [web-performance](frontend/web-performance/SKILL.md): Measuring and improving load and runtime performance, with SvelteKit and Cloudflare notes and an audit procedure.
- [web-ui](frontend/web-ui/SKILL.md): Browser behaviour for app UIs: native dialogs, scroll containers, sticky elements, infinite scroll, view transitions, navigation UI and value formatting.

## Tooling

- [dependency-updates](tooling/dependency-updates/SKILL.md): Keeping dependencies current in any ecosystem: a categorised report (safe updates, achievable and blocked majors, unused, replacements, security, pins, toolchain), then implementing and verifying the approved updates.

## Conventions

- Each `SKILL.md` ends with "Rules that always apply": at most about eight rules that matter in
  most tasks and are costly when missed. Everything else goes in `references/`.
- Rules are generic: no company, app or ticket names. Versions are stated where a rule can expire.

## License

MIT
