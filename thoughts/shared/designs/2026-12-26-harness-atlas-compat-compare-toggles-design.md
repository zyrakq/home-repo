---
date: 2026-12-26
topic: "harness-atlas: compat panel toggle, in-center placement, and compare/compat button active states"
status: validated
---

# Problem Statement

Three UX issues in the harness-atlas versions UI (`app/ui/src`):

1. **Compat panel is always visible.** The "Совместимость" (compat) panel renders whenever a version is focused (`compatFocusVersion` is non-null), with no way for users who don't need compat checks to dismiss it.
2. **The panel spans the full app width.** It occupies its own full-width grid row (`compat compat`) between the canvas row and the timeline, sitting under the sidebar and shrinking its height. It should appear only inside the components display block (`.center`), still at the bottom.
3. **No active-state indication on the compare button.** Entering compare mode — from the editor compare bar, the timeline button, or the files-panel file compare — never changes the button's appearance. The new compat toggle button needs the same treatment.

**Working assumption (stated to the user):** "панель сравнения" in item 2 refers to the compat panel. It is the only bottom panel that spans full width and affects the sidebar; in compare mode it shows the compared version (compareB). The version timeline is a thin always-present strip that hosts the buttons, so it is not the target.

# Constraints

- Lit + `@lit/localize`. State lives in `AtlasController` (`pages/atlas.controller.ts`); feature components are dumb views driven by properties and custom events.
- Active-state convention: `aria-pressed` attribute + CSS attribute selector (established by `.activity-button` in `atlas-page` and `.layout-btn` in `source-viewer`). No `.active`/`data-state` classes.
- i18n: every user-visible string via `msg()`; workflow `bun i18n:extract` → add ru `<target>` translations in `xliff/` → `bun i18n:build`. Never hand-edit `features/localization/generated/`.
- Persistence: best-effort `localStorage` with try/catch, `atlas-*` key convention (existing example: `atlas-compat-collapsed`).
- Implementation commits happen only inside the harness-atlas repo; never push.
- Preserve existing behavior: compat panel self-fetching (`getCompatHosts`/`getCompat`) and its internal collapse toggle with persistence; `compatFocusVersion` semantics (compareB during full compare, else activeVersion); timeline chip selection and compare-pick flow; file-compare flow and its exit.

# Approach

**Chosen:** controller-owned visibility flag + layout move into `.center` + shared pressed state on `ui-button`.

- Add a `compatOpen` boolean (default **false**) to `AtlasController` with a `toggleCompat()` method, persisted best-effort as `atlas-compat-open`.
- Remove the full-width `compat` grid row and the `.with-compat` layout modifier; render the compat panel inside `.center` at its bottom, visible only when `compatOpen` is true and a focus version exists.
- Add a "Compatibility" `ui-button` next to the compare button in the version timeline; it dispatches a `compat-toggle` event.
- Extend the shared `ui-button` with a pressed visual state keyed on `aria-pressed` (theme primary tokens, mirroring the activity-button pattern); both buttons opt in.

**Alternatives considered and rejected:**

- *Panel-managed visibility (toggle button inside the panel header):* contradicts the requirement to place the trigger next to the compare button in the bottom strip; once hidden, the panel leaves no way to reopen.
- *Keep the full-width row and only add the toggle:* does not fix the sidebar impact (user's item 2).
- *Per-instance pressed CSS in `version-timeline` instead of extending `ui-button`:* duplicates the established `aria-pressed` pattern and diverges from the shared button component both buttons already use.

# Architecture

**Before:** `atlas-page` `.layout` grid — rows `center side` / `compat compat` (only while a focus version exists, via `.with-compat`) / `timeline timeline`. The compat row spans both columns; the sidebar's height shrinks when it appears.

**After:** `atlas-page` `.layout` grid is fixed — rows `center side` / `timeline timeline`; no compat row. `.center` becomes a vertical flex container:

- main content (`canvas-viewport` or `source-viewer`): `flex: 1`, `min-height: 0`;
- compat panel (when `compatOpen` && focus version exists): `flex: none`, capped max-height (~40% of the center block) with internal scrolling so it can never starve the canvas.

The sidebar keeps its full height regardless of compat visibility. The timeline strip stays full-width and unchanged in position.

# Components

- **`shared/components/ui-button.ts`** — gains a reflected `aria-pressed` attribute and pressed styling (primary-soft background, primary border/text) that works across variants; both toggle buttons use it.
- **`features/versions/components/version-timeline.ts`** — new "Compatibility" button (same ghost/sm variant as the compare button), rendered only when a focus version exists (mirroring the compare button's ≥2-versions gating); `aria-pressed` bound to `compatOpen`; dispatches `compat-toggle`. The compare button gets `aria-pressed` bound to a single "any compare mode" flag; its label swap ("Compare" ↔ "Exit compare") keys off the same flag; clicking it while pressed exits whichever compare mode is active (component or file).
- **`pages/atlas.controller.ts`** — `compatOpen` field (default false) + `toggleCompat()` + best-effort persistence (`atlas-compat-open`); a derived getter for "any compare mode active" (component or file compare) consumed by the page.
- **`pages/atlas-page.ts`** — wires the `compat-toggle` event to `controller.toggleCompat()`; passes `compatOpen`, focus-version-exists, and any-compare flags to the timeline; renders the compat panel inside `.center`; removes the `.with-compat`/`compat` grid CSS; caps the panel height.
- **`features/versions/components/compat-panel.ts`** — internals unchanged (self-fetching, collapse, tooltips); only its container context changes.
- **i18n** — new `msg()` strings (compat button label + tooltip; any adjusted compare labels) plus ru XLIFF targets.

# Data Flow

1. **Compat toggle:** button click → `compat-toggle` event → `atlas-page` handler → `controller.toggleCompat()` → `compatOpen` flips and is persisted → page re-renders → panel shows/hides inside `.center`; button `aria-pressed` updates.
2. **Compare state (existing entry points unchanged):** timeline button / editor compare bar / files-panel menu → controller compare state → new derived any-compare flag → timeline compare button `aria-pressed` + label.
3. **Panel content (existing):** `compatFocusVersion` getter (compareB during full compare, else activeVersion) → compat panel `.version` property → the panel self-fetches hosts and the compat report.

# Error Handling

- `localStorage` restore/save is best-effort with try/catch (existing pattern): restore accepts only the exact string `'true'`; save failures log a warning and never break the toggle.
- Compat data fetch errors are already handled inside the compat panel (existing loading/error states).
- i18n falls back to source strings when a translation is missing.
- No new failure modes are introduced.

# Testing Strategy

- **`ui-button.test.ts`** — pressed attribute reflection and pressed styling behavior.
- **`version-timeline.test.ts`** — compat button rendered iff a focus version exists; `aria-pressed` bindings on both buttons; `compat-toggle` dispatch; compare label swap keyed on the any-compare flag.
- **`atlas.controller.test.ts`** — `toggleCompat()` flip + persistence (mocked `localStorage`, including failure cases); any-compare getter across component/file compare states; exit routing when the pressed compare button is clicked during file compare.
- **`atlas-page.test.ts`** — compat panel rendered inside the center block only when `compatOpen` && focus version exists; absent otherwise; the `.with-compat` layout variant is gone.
- **Manual** — run the dev server and verify all three UX items in the ru locale.

# Open Questions

None. The interpretation of "панель сравнения" as the compat panel was stated to the user before handoff.
