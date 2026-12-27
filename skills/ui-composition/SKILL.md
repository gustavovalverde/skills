---
name: ui-composition
description: Compose and visually verify product screens, components, forms, tables, navigation, and landing or pricing sections from the existing design system with the fewest elements that let the user act. Use when building, changing, reviewing, or polishing a screen or flow, including small tweaks, and before adding a button, badge, card, filter, banner, or block of explanatory text, even when the request only names a feature. Not for the wording of labels, errors, and messages (ui-copy), module and API boundaries (software-design), or documentation (docs-writing).
license: MIT
---

# Compose screens with less

Build each screen from what the project already has, give it one obvious next step, and remove every element that does not help the user act. Judge the composed screen at desktop and mobile widths, not components in isolation.

## Start from what exists

Read the project's design source of truth first: `DESIGN.md`, design-system docs, or the interface guide. If none exists, say so before inventing conventions.

Use the design system's components and tokens from one registry home, without app-local copies or ad-hoc color, radius, or variant overrides. Before building a common pattern, adapt the closest upstream component or example. Build new only when none fits, and place shared primitives in the design-system package.

When a shared component or token changes, apply it to every consumer and match neighboring screens: same shell, placement, and terminology.

## Give each view one next step

Each view has one primary action. Prefer role-based action containers enforced by types or lint rules over prose reminding callers which variants to pick. Group secondary actions in an overflow menu, use a compact select or filter over a row of large buttons, and collapse duplicate controls into one.

## Ask less in forms

Ask only for what the next step needs, lead with the primary goal, and collapse optional unstarted flows. Infer, default, and reuse known facts; generate identifiers instead of asking users to type them. Constrain input types, validate with the project's form library, allow skipping optional steps, and end long flows with an editable summary.

## Gotchas

- Icons depict actions clearly without words; reserve delete or trash glyphs for irreversible deletion or revocation, not reversible disablement. Put secondary detail in a tooltip or disclosure.
- State each fact once. Merge co-occurring warnings on the same action into one alert instead of stacking sibling alerts. Completed states drop deadlines and optional fields.
- Use semantic tokens only for their assigned role; destructive styling is for destructive commitments, and confirmations use the primary style.
- Align multi-column form tracks (for example with CSS `subgrid`) so wrapped localized labels never stagger sibling inputs, and errors expand downward without shifting siblings.
- Sticky bottom bars show separation while content sits beneath them and leave matching clearance in the scroll body.
- Open a collapsed disclosure before focusing an invalid field inside it.
- Keep badges small, wallet and social buttons side by side, and status tabs defaulting to All. When space runs out, remove content instead of shrinking text.
- Enable controls as soon as input is valid, reflecting settled post-mutation state rather than pre-refresh reads.

## Finish

Run the app and exercise the flow at desktop and mobile widths, including empty, error, busy, scrolled, and completed states. Test observable behavior (accessible names, focus, target size, real boundaries), never utility classes or mocked internals. Capture the changed UI, fix what the captures show, and report the result.

Use `ui-copy` when available for screen text, and follow the visual walkthrough reference for a repeatable multi-state browser check. When the user corrects a composition choice missing from the project guide, propose recording it there.

## References

- [Design system and primitives](references/design-system-and-primitives.md): read when adding or adapting shared primitives, wiring a component library, building secret inputs, or enforcing patterns mechanically.
- [Layout and state checks](references/layout-and-state-checks.md): read when composing multi-column localized forms, sticky footers, collapsed disclosures with inputs, or compound warnings.
- [Visual walkthrough](references/visual-walkthrough.md): read when auditing or polishing a running UI across desktop and mobile widths, locales, and interactive states.
