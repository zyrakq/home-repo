---
date: 2026-11-30
topic: "harness-atlas: git-URL version import + editable labels + duplicate prevention + version rename"
status: validated
---

# Design: Git version import, label editing, conflict pre-check, version rename

Follow-up to `2026-11-30-harness-atlas-loading-and-version-import-design.md` (already
implemented: ui-spinner, card-import removal, "Add version" button + minimal
archive-only dialog on atlas-page).

## Problem Statement

1. The atlas-page "Add version" dialog is archive-only; the user also wants to
   add a version **via Git URL** from the project page.
2. Version labels are not controllable:
   - archive: label falls back to the filename stem (editable field exists but
     is optional/empty by default);
   - git: label = ref name verbatim, not editable anywhere in the UI.
3. Duplicate labels are only caught **asynchronously** (the import returns 202,
   then the job fails with "duplicate version label …"). The user wants the
   conflict surfaced and resolvable **before** the import is started — including
   the ability to rename both the candidate and the already-existing version.

## Constraints / Facts (from code analysis)

- Backend: `app/src/api/jobs.rs` — `import_archive` (multipart `label` optional,
  fallback = file stem, lines ~138–152); `import_git` (one job per ref, label =
  ref name verbatim, lines ~199–203; empty `refs` array means "import ALL refs").
- Store: `UNIQUE(project_id, label)` on versions
  (`app/src/store/migrations/0001_init.sql:22`); `insert_version` maps unique
  violation to `StoreError::Conflict` → job fails asynchronously
  (`app/src/importer/jobs.rs:288–291, 351–355`). No overwrite, no auto-suffix.
- Wart: `reset_tree_dir` wipes `trees/{project}/{label}` before extraction even
  when the version insert later fails (comment: "the store — not the tree on
  disk — decides whether the label may be reused").
- **No rename API exists.** Versions are GET-only and immutable by design; label
  is baked into snapshot `provenance.label` (`adapter.scan(&tree_dir, &label)`)
  and into the tree dir path `trees/{project}/{label}`.
- Label is the unique client-facing key end-to-end (`VersionView` has no id;
  timeline chips, session cache `${project}/${label}`, snapshot route all key by
  label).
- UI: `ui-check-list` rows are plain checkboxes — no per-row text input;
  `ProjectsController.startImport` already supports
  `{ isNewProject: false, git: { url, refs } }` and archive mode.

## Approach

Five coordinated changes:

1. **Extract the import dialog** into a reusable component
   (`features/import/import-dialog.ts`) used by both pages — justified now that
   git mode is needed in both places (refs loading + checklist + progress rows
   would otherwise be duplicated).
2. **Git mode in the atlas-page dialog** via the extracted component.
3. **Editable candidate labels** (archive prefill + per-ref git labels).
4. **Client-side duplicate pre-check** with live inline errors; Start blocked
   until conflicts are resolved. Backend async failure remains the backstop.
5. **New backend rename endpoint** for existing versions, surfaced in the
   dialog's conflict UI as an alternative to renaming the candidate.

Rejected alternatives:
- *Keep two separate dialogs and duplicate the git-picker UI* — duplication of
  refs loading, checklist, progress rows in two pages; the extraction trigger
  predicted in the previous design has now occurred.
- *Backend auto-suffix on duplicate labels (v1.0 → v1.0-2)* — silent magic;
  the user explicitly wants explicit naming control instead.
- *Fixing the `reset_tree_dir`-wipes-tree-on-duplicate wart* — out of scope;
  harmless once the client pre-check prevents duplicates in practice. Noted for
  a future cleanup.

## Architecture / Components

### 1. Import dialog extraction (`app/ui/src/features/import/`)

- New component `import-dialog` owning all dialog state (the 12 `@state` fields
  currently in `projects-page.ts`: modalOpen, importMode, importTarget,
  importConflict, gitUrl, gitRefs, selectedRefs, archiveFile, archiveLabel,
  importError, importing).
- Props: `open`, `target: string | null` (project id; `null` = creation flow),
  `existingLabels: string[]` (for conflict pre-check), and an injected
  `ProjectsController` instance (already injectable: any
  `ReactiveControllerHost`, injectable deps).
- Emits: `import-completed` (after all jobs succeed; payload = imported labels),
  `closed`.
- Mode switch visible only when `target === null` (creation); with a target both
  `git` and `archive` modes are available (this changes the previous
  "target ⇒ archive-only" rule).
- `projects-page.ts` hosts the dialog for the "Add project" creation flow; the
  now-inert `importTarget` plumbing and dialog markup/styles move out of the
  page. Existing dialog tests move to the new component's test file.
- `atlas-page.ts` replaces its minimal archive-only dialog with the shared
  component (`target = projectId`, `existingLabels` from `AtlasController`).

### 2. Git mode on atlas page

- Comes free with the extracted dialog: URL field → `listGitRefs` →
  `ui-check-list` (nothing preselected — empty selection must stay
  unsubmittable because backend empty `refs` = "import all") → Start.
- Orchestration: `ProjectsController.startImport({ project, isNewProject:
  false, git: { url, refs } })` — one job per ref, progress row per job.

### 3. Editable candidate labels

- **Archive:** the label field is prefilled with the selected file's stem
  (replacing "optional/empty") and always editable; empty value falls back to
  the stem as today.
- **Git:** extend `ui-check-list` with an optional editable-label mode: for each
  **selected** row, render an inline text input pre-filled with the ref name;
  unselected rows stay plain checkboxes. The submit payload becomes a mapping
  ref → label instead of a plain ref list.
- API change: `importGit` request body gains optional per-ref labels —
  `refs: string[]` stays valid (verbatim labels), new shape
  `refs: [{ ref, label }]` (or a parallel `labels` map — planner picks the
  cleaner wire shape). Backend `import_git` uses the supplied label per ref
  instead of `git_ref.clone()`; validation: label non-empty, trimmed.

### 4. Duplicate pre-check (client-side)

- The dialog validates every candidate label live against:
  (a) `existingLabels`, (b) other candidates in the same submission.
- Conflicting rows get an inline error + the Start button stays disabled until
  every conflict is resolved (rename candidate, or rename existing version —
  see below).
- Backend async job failure remains as the backstop; the dialog already
  surfaces failed job rows.

### 5. Version rename (backend + UI)

- New endpoint: `PATCH /api/projects/{name}/versions/{label}` with body
  `{ label: newLabel }`.
  - 404 unknown project/version; 400 empty label; 409 if `newLabel` already
    exists in the project (`StoreError::Conflict` → existing error envelope).
  - Effects (single transaction where possible):
    1. update the `versions` row label (`UNIQUE(project_id, label)` enforces
       conflict),
    2. rename the tree dir `trees/{project}/{old}` → `trees/{project}/{new}`
       (fail-safe: if the dir is missing, proceed with the DB rename and log),
    3. update the stored snapshot's `provenance.label` (and any stored
       `source_tree` path referencing the old dir — planner verifies the exact
       storage: snapshot serialized in the DB row vs on disk).
  - This is the first mutation of versions — document the deliberate exception
    to the "immutable versions" rule in the store/ops code and design comment.
- `StoreOps` gains a `rename_version(project, old_label, new_label)` operation;
  MockStore mirrors it.
- `atlas-api.ts` gains `renameVersion(project, oldLabel, newLabel)`.
- UI surface (scoped to the import flow, per request): in the dialog's conflict
  UI, each conflicting candidate offers two actions:
  - **Rename candidate** — inline edit of the candidate label (default), or
  - **Rename existing version** — calls the rename endpoint for the conflicting
    existing label (inline input prefilled with the existing name), then
    re-runs the pre-check and enables Start.
- Out of scope (YAGNI): general rename affordance on timeline chips, renaming
  during job execution, renaming the active version's snapshot cache
  invalidation beyond the existing reload path (`AtlasController.init()`
  clears/rebuilds state).

## Data Flow

1. "Add version" → dialog opens (target = current project, existingLabels from
   AtlasController).
2. User picks mode: archive (file → label prefilled from stem) or git (URL →
   refs → per-ref editable labels).
3. Live pre-check flags any label colliding with existing versions or other
   candidates; user resolves by renaming candidates inline or renaming an
   existing version via PATCH.
4. Start → `startImport(...)` → per-ref/per-archive jobs tracked via SSE +
   polling (existing machinery).
5. All jobs succeed → dialog emits `import-completed` → atlas-page calls
   `AtlasController.init()` and activates the newly imported label(s)
   (existing before/after label-set diff). projects-page reloads the project
   list (existing trailing `init()`).

## Error Handling

- Candidate label empty after edit → inline validation, Start blocked.
- Rename endpoint failures (404/409/400) surface inline in the dialog.
- Job failures keep the existing per-row error display; dialog stays open.
- Tree-dir rename failure on backend: DB rename still applies, failure logged;
  snapshot provenance update is best-effort (documented).

## Testing Strategy

- Backend: rename endpoint tests (success incl. tree dir move + provenance
  update; 404; 409 duplicate; 400 empty), git import with custom labels,
  MockStore rename mirror.
- `ui-check-list`: editable-label mode (input appears for selected rows only,
  prefill = ref name, value change reflected in submit payload).
- `import-dialog` (new): mode switch rules, archive prefill, git flow, live
  conflict pre-check (vs existing + vs other candidates), rename-existing
  action, `import-completed` payload; existing projects-page dialog tests move
  here.
- `projects-page` / `atlas-page`: hosting wiring only (open/close, controller
  injection, existingLabels passed, post-success reload/activation).
- Full `bun test` + `bun run pre-build` + `bun run i18n:extract`.

## Open Questions

- Exact storage of the snapshot (DB column vs file) and of `source_tree` —
  planner verifies and picks the provenance-update mechanism.
- Wire shape for per-ref labels (`refs: [{ref, label}]` vs parallel map) —
  planner decides based on the existing `GitImportRequest` handling.
