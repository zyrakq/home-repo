---
date: 2026-11-30
topic: "harness-atlas: centered loading spinner + Add version on project page"
status: validated
---

# Design: harness-atlas UI fixes — loading state & version import placement

## Problem Statement

Two UX issues in `collection/project-stack-collection/stacks/tools/harness-atlas`:

1. **Start page loading state is ugly.** When the project list loads, two large
   skeleton cards (`<ui-skeleton lines="4" height="120px">`) are rendered. A
   centered loading spinner is preferable.
2. **Redundant "Import version" button on project cards.** Projects can only be
   added via import anyway, so a per-card import button is noise. Adding a new
   version to an existing project belongs on the project page, next to the
   existing versions in the timeline — not on the card in the list.

## Constraints

- Lit-based UI at `app/ui/src/` (web components, `msg()` for i18n).
- `version-timeline` is a dumb view: props in, one event out. Keep it that way.
- Import orchestration (job tracking via SSE + polling fallback) lives in
  `ProjectsController` — do not duplicate it.
- Existing tested flows in `projects-page.test.ts` / `projects.controller.test.ts`
  must not regress.
- No new dependencies.

## Approach

Three small, independent changes:

1. **New `ui-spinner` shared component** + use it centered in the loading branch
   of the projects page.
2. **Remove the "Import version" button from project cards** on the projects page.
3. **Add an "Add version" button to the version timeline** on the atlas page,
   opening a minimal archive-only import dialog that reuses `ProjectsController`
   for orchestration.

Rejected alternatives:
- *Navigate to `/` with a query param to pre-open the import dialog* — cheap,
  but leaves the atlas page and loses the open snapshot/version context.
- *Extract the whole import dialog into a reusable component* — correct in the
  long run, but a large refactor of ~12 state fields, 10+ methods and styles in
  `projects-page.ts` with regression risk, for a single new usage. YAGNI.

## Architecture / Components

### 1. `ui-spinner` (new)

- New file: `app/ui/src/shared/components/ui-spinner.ts`.
- Small indeterminate spinner, CSS-only animation (pattern already exists inside
  `ui-button`'s `loading` state — `shared/components/ui-button.ts`, `.spinner`).
- Register in the shared components barrel/exports as other `ui-*` components are.
- Register in `shared/components/ui-skeleton.ts`-style tests: one small test file.

### 2. Projects page (`app/ui/src/pages/projects-page.ts`)

- `renderBody()` loading branch (lines ~506–513): replace the `.cards` + two
  `<ui-skeleton>` with a centered `<ui-spinner>` (container with centered flex
  layout and comfortable vertical padding).
- Error branch (`ui-empty-state` + Retry, lines ~493–505) and empty branch stay
  unchanged.
- Card markup (lines ~544–568): **remove** the `card-import` `<ui-button>`
  (icon `upload`, label "Import version") and its click handler call. Keep the
  `card-delete` button. The `e.stopPropagation()` guard for delete stays.
- `openImportVersion()` (lines ~144–150) becomes unused by the cards — keep it
  only if the new query-param-free entry point needs it; otherwise remove it and
  its test.

### 3. Version timeline (`app/ui/src/features/versions/components/version-timeline.ts`)

- Add an "Add version" icon button (`ui-button`, icon `plus`/`upload`):
  - in `.wrap` **after** the right scroll arrow (line ~99) — fixed position
    outside the scrolling `.track`, so it does not participate in the
    `_updateOverflow()` / `_scrollActiveChipIntoView()` logic (do **not** give it
    the `chip` class);
  - also in the empty state (line ~84): replace the bare "No versions imported
    yet." span with the message + the same button.
- The button emits a new `add-version` `CustomEvent`
  (`bubbles: true, composed: true`), same pattern as `emitSelect()`.
- Component stays dumb: no import logic inside.

### 4. Atlas page (`app/ui/src/pages/atlas-page.ts`)

- Listen for `add-version` from `<version-timeline>` (render block, lines
  ~304–310) and open a **minimal archive-import dialog**:
  - `modal-dialog` with: archive file drop-zone (reuse the markup/interaction
    pattern from the archive mode of the import dialog in `projects-page.ts`,
    lines ~644–716), optional version label field, error text, "Start import"
    button with `?loading`.
  - Archive-only: no git tab, no project name field, no mode switch.
- Orchestration: instantiate a `ProjectsController` on `atlas-page` (it accepts
  any `ReactiveControllerHost` and injectable deps) and call
  `startImport({ project: <projectId>, isNewProject: false, archive: {...} })`.
  The trailing `init()` (projects list reload) inside `startImport` is harmless —
  one extra `listProjects` call; do not modify `ProjectsController` for this.
- On import success: close the dialog, call `AtlasController.init()` to reload
  versions, then activate the newly imported version (latest label) via
  `setVersion()`.
- While a version import job runs, disable the "Add version" button (bind to the
  `ProjectsController.importRunning` state).

## Data Flow

1. User clicks "Add version" in the timeline → `add-version` event → atlas page
   opens the dialog.
2. User picks an archive file (+ optional label) → "Start import" →
   `ProjectsController.startImport(...)` → `atlas-api.importArchive()`
   (POST `/api/projects/:project/imports/archive`) → job tracked via
   `subscribeJobEvents()` (SSE with polling fallback).
3. Job succeeds → dialog closes → `AtlasController.init()` reloads versions →
   `setVersion(newLabel)` activates the fresh version.
4. Job fails → error shown inside the dialog; dialog stays open for retry.

## Error Handling

- Import errors (API `ApiError`, job failure) render inside the dialog
  (`importError`-style state), matching the existing dialog behavior.
- Name conflict (409) cannot occur here: the project already exists and
  `isNewProject: false`; surface any 409 as a generic error text.
- Projects list load error keeps the existing `ui-empty-state` + Retry.

## Testing Strategy

- `ui-spinner.test.ts`: renders, is visible.
- `projects-page.test.ts`: remove/adjust tests asserting the card "Import
  version" button; add a test that the loading branch renders `ui-spinner` and
  not `ui-skeleton`.
- `version-timeline.test.ts`: button present in populated and empty states;
  `add-version` event emitted on click.
- `atlas-page.test.ts`: `add-version` opens the dialog; submit calls
  `startImport` with `isNewProject: false`; success closes dialog, reloads
  versions and activates the new one; failure keeps dialog open with error.

## Open Questions

None.
