# Forms and feedback

## Forms

- Every control has a visible label tied to it (`<label for>`, or the control inside the
  `<label>`). A placeholder isn't a label.
- Show errors as text by the field, linked with `aria-describedby`, plus `aria-invalid="true"`.
- On a failed submit, move focus to the first invalid field or to an error summary.
- Give personal-data fields their `autocomplete` token (`email`, `name`, `new-password`).
- Never block paste or password managers. One-time codes use `autocomplete="one-time-code"`.
- Don't ask again for what the user gave earlier in the same process: prefill it.
- SvelteKit: remote form fields spread with `.as(...)` get `aria-invalid`, but the error text
  isn't linked and nothing is focused on failure; `use:enhance` resets focus only on success.

## Loading and live regions

- A spinner carries `sr-only` text saying what's loading.
- `aria-busy` on a loading region is a hint only; support varies. The status message is what
  users hear.
- A live region (`role="status"`, or `role="alert"` for urgent errors) must be in the DOM before
  its text changes: mount it with the page and keep it mounted.
- Announce results that appear on request (Show more) through it.
- To repeat a message, clear the region, wait a tick (Svelte: `await tick()`), then set it.
- Keep values that tick (prices, timers, counters) out of live regions, or every change is read.
  Offer a way to read the current value on demand.

## Toasts and timeouts

- Toasts are announced through a persistent live region.
- A toast with an action, or one the user must read, doesn't vanish before they can read it,
  or stays recoverable.
- A session timeout warns first and lets the user extend it.

## Sources

- SC 3.3.1 Error Identification: https://www.w3.org/WAI/WCAG22/Understanding/error-identification.html
- SC 1.3.5 Identify Input Purpose: https://www.w3.org/WAI/WCAG22/Understanding/identify-input-purpose.html
- SC 3.3.8 Accessible Authentication: https://www.w3.org/WAI/WCAG22/Understanding/accessible-authentication-minimum.html
- SC 4.1.3 Status Messages: https://www.w3.org/WAI/WCAG22/Understanding/status-messages.html
- SC 2.2.1 Timing Adjustable: https://www.w3.org/WAI/WCAG22/Understanding/timing-adjustable.html
- MDN live regions: https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Guides/Live_regions
