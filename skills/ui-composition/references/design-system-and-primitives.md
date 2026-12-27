# Design system and primitives

Use this reference when adding or adapting a shared primitive, wiring a component library, building credential or secret inputs, or deciding whether to enforce a UI invariant mechanically.

## Primitive selection hierarchy

Choose the lowest-cost layer that meets the interaction and accessibility contract:

1. Reuse an existing local primitive from the design-system package when it satisfies the contract.
2. Add or adapt the matching upstream component (for example, shadcn/Base UI or Radix) before writing reusable behavior from scratch.
3. Wrap the headless library directly only inside a focused adapter that owns a product-specific lifecycle, layout, or focus contract.
4. Keep native HTML controls and disclosures (such as `<details>`) when a styled component would add runtime without adding required behavior.

## Single registry home

Keep component registry configuration (such as `components.json`) exclusively inside the design-system package, never duplicated per app.

- Pin the CLI version and inspect upstream changes before applying them (`view`, then `--dry-run`, then `--diff`).
- Preserve upstream anatomy, variants, and interaction states; record every intentional product addition in the component's docs and policy.
- Delete temporary staging directories and generated utility duplicates once adapted into the design-system package.
- Propagate shared primitives to every app that needs them instead of keeping app-local copies.

## Secret input contract

When two or more forms edit passwords, API keys, or secrets, promote a single `SecretInput` primitive into the design-system package rather than repeating local password toggles:

- Mask by default (`type="password"`), with `autoComplete="new-password"`, `spellCheck={false}`, `autoCapitalize="none"`, and `autoCorrect="off"` (allowing call sites to override).
- Allow paste and never trim whitespace silently; surface leading or trailing whitespace explicitly so users can fix or remove it.
- Keep `toggleLabel` fixed as the reveal button's `aria-label` and communicate visibility through `aria-pressed`. Never combine a dynamic `aria-label` with `aria-pressed`, because screen readers announce conflicting state flips.
- Keep a 44×44px target on coarse pointers, preserve input `ref`, value, and caret/focus when toggled, and disable both input and toggle when `disabled` is set.
- Re-mask automatically when the enclosing `<form>` emits a `reset` event.

## Credential custody taxonomy

Classify credential fields by sensitivity and keep pre-save, resting, and replace states consistent:

| Field class | Before save | Resting (after save) | Replace |
| --- | --- | --- | --- |
| Public identifiers | Plain `Input` (`inputMode="numeric"` when digits-only preserves leading zeros) | Read-only definition-list text (`<dl>`), never disabled inputs | Prefilled; warn before changing if historical records or linked credentials depend on it |
| Secret strings | `SecretInput` with reveal toggle and whitespace warning | Write-only saved status or date, never fake bullet placeholders (`••••••••`) | Empty `SecretInput` stating the prior secret is hidden for security |
| Certificates and private keys | File upload default (`Attachment` pattern) plus a flush inline link to toggle paste mode | Public cert shows expiry; private key shows saved status or date | Re-upload or paste with client-side checks for size limits, swapped cert/key files, and encrypted keys |

## Enforce invariants mechanically

When prose rules and code-review comments fail to prevent repeated drift, move the rule up the enforcement ladder:

1. **Role-based typed APIs:** Have footer or action-group components accept semantic roles (`back`, `remove`, `help`, `alternates`, `cancel`, `primary`) instead of arbitrary button children with caller-picked variants. Illegal compositions (two primaries, ghost alternates) then fail to compile.
2. **Lint rules:** Add a targeted static rule to reject raw buttons inside footers, variant props on role objects, and visual-reordering classes (`flex-col-reverse`, `order-*`) that break DOM-equals-visual Tab order.
3. **Rendered browser audits:** Run an automated check over rendered screens to verify at most one filled primary, primary placed last in its footer, visual-equals-DOM Tab order, and no positive `tabindex`.

## Test observable behavior, not implementation

UI unit tests should verify product contracts that survive refactors:

- Assert accessible names, roles, target sizes, focus movement, form validation, submission payloads, and error recovery.
- Do not assert Tailwind utility class strings, internal sentinel DOM nodes, or mocked application modules (such as configuration, telemetry, or server helpers).
- Verify rendered geometry, sticky-bar overlap, clipping, and visual alignment in a real browser test or walkthrough.
