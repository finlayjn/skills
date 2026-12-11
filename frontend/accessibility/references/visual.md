# Visual

## Contrast and size

- Text needs 4.5:1, large text (24px, or 18.66px bold) 3:1. Control edges, focus indicators
  and meaningful icons need 3:1 against what's next to them.
- Measure against the surface the text actually sits on, in every theme: a muted colour that
  passes on the page can fail on a darker card. Translucent text (Tailwind's `/50`) and soft
  or ghost styles fail most often; compute the blended colour.
- Pointer targets are at least 24×24 CSS px, or spaced so 24px circles centred on them don't
  overlap. Inline links and targets with an equivalent elsewhere are exempt. Aim for 44px on
  touch screens (AAA) where the layout allows.

## Motion

Reduced motion is AAA (SC 2.3.3); follow it anyway.

- Under `prefers-reduced-motion: reduce`, remove movement: slides, zooms, parallax, smooth
  scrolling, view transitions. Opacity and colour fades can stay and keep changes visible.
- Put entrance animations that move (slide, zoom) and `scroll-behavior: smooth` under
  `prefers-reduced-motion: no-preference` (Tailwind: `motion-safe:`); a fade can run either
  way. Scripted smooth
  scrolling checks `matchMedia('(prefers-reduced-motion: reduce)')`.

## Zoom and reflow

- Never set `maximum-scale` or `user-scalable=no`.
- Size text in `rem`. Content survives 200% text size and the WCAG text-spacing overrides
  without clipping or overlap.
- Content reflows to one column at 320 CSS px wide (256px tall for horizontal scrollers).
  Side-by-side panels gate on height as well as width, size to their content and fall back to
  one scrolling column.

## Sources

- SC 1.4.3 Contrast: https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html
- SC 1.4.11 Non-text Contrast: https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html
- SC 2.5.8 Target Size: https://www.w3.org/WAI/WCAG22/Understanding/target-size-minimum.html
- MDN reduced motion: https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion
- SC 1.4.10 Reflow: https://www.w3.org/WAI/WCAG22/Understanding/reflow.html
- SC 1.4.12 Text Spacing: https://www.w3.org/WAI/WCAG22/Understanding/text-spacing.html
