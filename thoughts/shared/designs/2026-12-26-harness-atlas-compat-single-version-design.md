---
date: 2026-12-26
topic: "Harness-Atlas Compat Single-Version Access"
status: validated
---

# Problem Statement

The compat panel answers "will plugin version X work on opencode tag Y" — a
single-version question. The API (`GET /api/projects/{name}/compat`) is
single-version by design: one plugin snapshot, one host surface; `olderTag` is
an optional *host* tag used only for rename hints, and a test covers calling
compat with just `version` + `tag`.

But the UI renders `<compat-panel>` only inside two-version compare mode
(`showCompat = compareActive && compareA && compareB` in
`app/ui/src/pages/atlas-page.ts`), fed with `compareB`. Users must pick two
versions to see compat for one.

# Constraints

- Zero changes to `crates/analyzer` and `app/src/api/compat.rs` — the API
  already supports single-version compat.
- `compat-panel.ts` component logic stays as-is (already version-agnostic:
  props `project` + `version`).
- Reuse the existing atlas-page grid layout (`.with-compat` row).
- All existing tests stay green (`bun test` in `app/ui`); cargo untouched.

# Approach

Relax the render gate in `atlas-page.ts`: the panel is visible whenever a
version is in focus — compare mode not required.

Focus-version resolution:

- Compare mode active AND both sides picked → `compareB` (today's behavior,
  unchanged).
- Otherwise → `activeVersion` (the selected timeline chip).
- No version in focus at all → panel hidden.

Alternatives considered and rejected:

- Per-chip compat action in the timeline — extra clicks, extra component code,
  no gain.
- A "Compat" toggle button — re-hides the feature; discoverability is exactly
  the problem we are fixing.
- A separate route/page — overkill for one panel.

# Architecture

Pure UI rewiring inside the atlas page layer. The controller derives the focus
version; the page renders the panel from it. No new services, types, or
endpoints.

# Components

- `app/ui/src/pages/atlas.controller.ts` — expose a derived compat focus
  version (`compareB` when both compare sides are set, else `activeVersion`).
- `app/ui/src/pages/atlas-page.ts` — replace the `showCompat` gate with
  "focus version exists"; pass the focus version to `<compat-panel>`; apply
  the `.with-compat` layout whenever the panel is visible.
- `app/ui/src/features/versions/components/compat-panel.ts` — doc-comment fix
  only: `version` is "the version to check", not "the newer compare side".

# Data Flow

Timeline chip click (outside compare) → `version-selected` → `setVersion` →
`activeVersion` → panel refetches `getCompatHosts(project, version)` then
`getCompat(project, version, selectedTag, olderTag)` — identical to today's
compare flow, just triggered by single-version selection.

# Error Handling

Unchanged: the panel already renders reason-keyed empty states
(`no_host_project`, `no_surface_for_tag`, `unknown_version`) and the
"designate a host project" hint when no host is designated. Side benefit: the
no-host hint becomes visible immediately on a fresh plugin project instead of
being buried behind compare mode.

# Testing Strategy

- Update `atlas-page.test.ts`: panel renders for the active version with
  compare mode OFF; still uses `compareB` when both compare sides are set;
  hidden when no version is in focus.
- `compat-panel.test.ts` unchanged (component untouched).
- Full `bun test` + build in `app/ui` green; `cargo test` untouched.

# Open Questions

None.
