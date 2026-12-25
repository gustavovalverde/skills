# Layout and state checks

Use this reference when composing multi-column localized forms, sticky footers, collapsed disclosures with inputs, compound warnings, or state-dependent copy.

## Align multi-column localized forms with CSS subgrid

Translations frequently turn a single-line label into two lines while the sibling column stays on one line. In a normal grid of stacked field cards, the wrapped label pushes its input, hint, and error row lower than its neighbor.

Use CSS `subgrid` on desktop so both columns share explicit label, input, hint, and error tracks:

```tsx
const hasRowError = Boolean(errorA || errorB);

<div
  className={
    hasRowError
      ? "grid gap-6 sm:grid-cols-2 sm:grid-rows-[auto_auto_auto_auto] sm:gap-x-6 sm:gap-y-3"
      : "grid gap-6 sm:grid-cols-2 sm:grid-rows-[auto_auto_auto] sm:gap-x-6 sm:gap-y-3"
  }
>
  <Field className={hasRowError ? "sm:row-span-4 sm:grid sm:grid-rows-subgrid" : "sm:row-span-3 sm:grid sm:grid-rows-subgrid"}>
    <FieldLabel className="sm:self-end">...</FieldLabel>
    <Input ... />
    <FieldDescription className="sm:mt-0 sm:self-start">...</FieldDescription>
    {errorA ? <FieldError>{errorA}</FieldError> : null}
  </Field>
  <Field className={hasRowError ? "sm:row-span-4 sm:grid sm:grid-rows-subgrid" : "sm:row-span-3 sm:grid sm:grid-rows-subgrid"}>
    ...
  </Field>
</div>
```

- `sm:self-end` on labels keeps inputs aligned horizontally on the same baseline regardless of wrapping.
- `sm:self-start` on descriptions aligns helper text immediately below both inputs.
- Expanding to a fourth row only when an error exists keeps validation errors moving downward without shifting the sibling field.

## Separate sticky bottom bars dynamically

A sticky commit or action bar that looks identical whether resting or floating blends into scrolled content and appears to clip form fields underneath it.

- Place a zero-height `aria-hidden="true"` sentinel immediately after the sticky bar and observe it with `IntersectionObserver`.
- When the sentinel is not intersecting, apply a top border and elevation shadow so scrollable content clearly passes beneath the bar.
- Give the scroll body matching bottom padding so the final field clears the bar completely when scrolled to the bottom.
- Omit the sentinel and elevation styling when the bar is not pinned.

## Expand collapsed disclosures before focusing errors

When validation fails on an optional input inside a collapsed `<details>` or accordion:

1. Detect whether any invalid field resides inside the disclosure.
2. Open the disclosure synchronously before calling `.focus()` on the invalid field.
3. Keep the inline error message associated with that field via `aria-describedby` and `aria-invalid` so screen-reader and keyboard users reach both the control and the recovery hint together.

## Merge co-occurring warnings

Two overlapping risk conditions on one action (for example, rotating credentials when both historical payments and linked secondary credentials exist) should render as one consolidated warning alert, not two stacked boxes. Write one specific message covering both consequences and keep individual alerts for single-condition states.

## Match icon semantics to reversibility

Reserve delete or trash icons for irreversible deletion or revocation confirmations. A reversible disable or pause action should use plain text or a non-destructive icon so users do not hesitate over unintended permanent loss.

## Read settled state and update conditional copy

- Compute dependent routing, readiness, or selection banners **after** any mutation or background refresh commits. Firing dependent reads in parallel with a refresh can flash a stale warning on the very transition that just succeeded.
- Never show a verified state from a transport or idempotency check that did not authenticate the user's real credentials.
- When a selector is hidden because only one option is usable, switch adjacent explanatory copy to describe the actual state without mentioning switching back to an absent control.
