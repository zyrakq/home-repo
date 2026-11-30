---
date: 2026-11-30
topic: "harness-atlas: forbid whitespace in version labels (git-url flow)"
status: validated
---

# Design: no whitespace in version labels added via git-url

Small follow-up to
`2026-11-30-harness-atlas-git-import-and-version-rename-design.md` (implemented:
git-url import with per-ref editable labels, PATCH version-rename endpoint,
shared import-dialog with editable candidate labels).

## Problem Statement

Version labels added through the git-url import flow must not contain spaces.
Currently a user can type any label (including ones with spaces) into the
per-ref label inputs and into the rename-existing input of the conflict UI.

## Constraints / Facts

- Git ref names themselves can never contain spaces, so the backend check
  effectively guards **custom** labels supplied via the `Labeled` variant of
  `GitRefSpec` (api/jobs.rs `import_git`) and the rename endpoint.
- The rename endpoint (`PATCH /api/projects/{name}/versions/{label}`) is part
  of the same conflict-resolution flow; without validation there the invariant
  is bypassable.
- Archive flow is explicitly **out of scope**: archive labels legitimately
  derive from file names, which may contain spaces.

## Decision

Whitespace = any Unicode whitespace character (spaces, tabs, newlines), checked
as "label contains no whitespace" (`label.chars().any(char::is_whitespace)`
backend; `/\s/u` frontend). Empty/blank labels are already rejected elsewhere.

## Changes

### Backend

1. `app/src/api/jobs.rs` — `import_git`: after resolving each ref's label
   (custom or verbatim), reject the whole request with 400 `validation_error`
   ("version label `X` must not contain whitespace") before any job is started.
2. `app/src/api/versions.rs` — rename handler: the new label must contain no
   whitespace → 400 `validation_error` (same message pattern). Existing labels
   with spaces remain readable/usable; they just cannot be renamed *to* another
   spaced label.

### Frontend (`app/ui/src/features/import/import-dialog.ts`)

3. Git candidate labels: live validation on the per-ref label inputs — inline
   error (reuse the form-field `error` prop pattern already used for 409
   conflicts) and Start disabled while any candidate label contains whitespace.
4. Rename-existing inline input: same live validation; blocked until valid.

New i18n message for the error text (extract via `bun run i18n:extract`).

## Error Handling

- Backend rejects synchronously with the standard error envelope
  (`validation_error` → 400); no job is created for a rejected request.
- Frontend never submits an invalid label (button disabled + inline error), so
  the backend check is a backstop, mirroring the existing conflict pre-check
  philosophy.

## Testing Strategy

- Backend: `import_git` with a spaced custom label → 400 and no jobs created;
  rename endpoint with a spaced new label → 400; valid labels still pass
  (existing tests keep passing).
- Frontend: dialog git label with a space → inline error + Start disabled;
  clearing the space re-enables; rename-existing input with a space → error +
  blocked; archive flow unaffected (spaced archive labels still allowed).
- Full verification: `cargo test`, `cargo test --no-default-features`,
  `bun test`, `bun run pre-build`, `bun run i18n:extract`.

## Open Questions

None.
