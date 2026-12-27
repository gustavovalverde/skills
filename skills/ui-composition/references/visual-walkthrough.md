# Visual walkthrough

Use this repeatable four-step loop when auditing or polishing a running product UI before merge or after a UI change. Passing unit tests and resting idle screenshots do not catch layout drift, sticky-bar overlap, broken focus inside disclosures, or console noise.

## 1. Ground truth and scope

Read the project's interface guide, voice rules, and design-system docs first. List:

- Every affected screen and neighbor sharing its decision group.
- Every relevant state: `idle`, `empty`, `busy`, `error`, `scrolled`, and `completed`.
- Supported locales (always include the longest locale alongside the default).
- Viewports: `390x844` mobile and `1280x800` desktop at minimum; add `320x568` when layout changes there.
- Exact evidence binding: commit SHA, URL, or working-tree state.

## 2. Inspect resting composition before the diff

Open source-bound captures or the running app before reading implementation code. For each resting screen, record:

- The user's task and recognizable object.
- Current state and money or consequence.
- The single primary action, alternatives, and utilities.
- The unique job of each supporting sentence.

Flag visual competition, clutter, repeated facts, and internal jargon before looking at markup.

## 3. Run six interactive probes

Trigger real transitions in the browser across the scoped viewports and locales:

| Probe | What to do | What fails |
| --- | --- | --- |
| Localized wrapped labels | Open multi-column forms in longer locales (such as Spanish) and trigger field errors | Sibling inputs or hints stagger vertically; errors shift the adjacent column |
| Scrolled sticky chrome | Fill a long form and scroll to the final input beside sticky headers or footers | Sticky bar blends into content with no border/shadow cue, or clips the last field |
| Errors inside disclosures | Submit invalid input inside a collapsed `<details>` or accordion | Disclosure stays closed, focus is lost, or the error is hidden from view |
| Compound warnings and conditional copy | Trigger co-occurring warnings on one action, and test single-option states where a selector is hidden | Two sibling warning boxes stack; copy references switching to a control that is not rendered |
| Keyboard, touch, and overlays | Tab through the screen and open/close dialogs, menus, and disclosures on mobile and desktop | Tab order disagrees with visual order, focus escapes or fails to restore, coarse targets fall below 44px, or a trash icon marks reversible disablement |
| Console and network cleanliness | Watch browser console and network during every flow | Unexpected 4xx/5xx responses, non-production analytics 404s, hydration mismatches, or uncaught errors |

## 4. Triage, fix, and sign off

Classify every finding into three buckets so real blockers never blur with polish or gaps:

- **Blocking:** broken flow, wrong or stale post-mutation state, obscured or clipped control, broken keyboard focus, or misleading consequence.
- **Polish:** multi-column alignment drift, stacked warnings, noisy chrome, off-context conditional copy, or mismatched icon semantics.
- **Evidence limits:** unexercised states, unavailable fixtures, or external blockers.

Fix blocking and agreed polish items, keeping UI tests focused on observable behavior rather than Tailwind classes or mocked internals. Re-capture affected states after each fix. For major flows, run an independent reviewer using the user task and fresh captures before sharing the diff.

### Gotchas

- Resting idle screenshots hide wrapped-label drift, sticky-bar overlap, collapsed-disclosure focus bugs, and stale post-mutation banners; trigger the transitions live.
- Analytics scripts returning 404 in staging or local builds create noise that masks real console errors; gate them by environment.
- Separate composition judgment from interaction qualification: a clean screenshot does not verify keyboard focus, saved progress, or resume behavior.
