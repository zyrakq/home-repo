---
date: 2026-12-21
topic: "harness-atlas cross-project compat"
status: validated
---

# Cross-Project Compat — Design

## Problem Statement

The version-compare compat panel can never render a verdict (Full/Partial/Incompatible). Three structural gaps, all verified in source:

1. **Flavor is unreachable via API.** A project's flavor (plugin vs host) lives in its view-state JSON doc. The view-state PUT whitelist silently strips unknown keys, so no API or UI path can set `flavor: host`. Only direct store access can.
2. **Same-project lookup makes the required data combination unattainable.** The compat endpoint resolves both the plugin version snapshot and the host surface from the same project. But host surfaces are written only for host-flavor imports (which store no version rows), and version snapshots only for plugin-flavor imports (which store no surfaces). No project can ever satisfy both sides of the lookup.
3. **No backfill and wrong wiring.** Nothing re-populates surfaces for already-imported tags, and the panel passes the plugin version's label as the host tag.

User-visible symptom: "No host surface data for this tag." on every compare.

## Constraints

- **Crate purity**: `crates/analyzer` stays pure (no IO, no tokio/axum/sqlx). The compat engine already accepts `(plugin snapshot, host surface, older surface, sdk range)` — this design changes zero crate code.
- **Migrations are forward-only**; existing databases must survive. Flavor backfill must migrate the view-state hack's data.
- **Archives are never persisted** (extract-only). Trees persist on disk after import; the tree dir is reset only immediately before re-extraction of the same label. Any rescan must work from on-disk trees.
- **UI stack**: existing lit components + `apiFetch` seam; no new frameworks or state libraries.
- All file contents and commit messages in English; implementation commits land in the harness-atlas repo only; cargo commands run from the harness-atlas repo root.

## Approach

**Cross-project compat**: the plugin version comes from the current project; the host surface comes from a *designated host project* pointed to by `projects.host_project_id`.

Why this over the alternatives:

- **Forcing both flavors into one project** — rejected: import behavior is flavor-gated per project, so the combination is unattainable by construction (this is the bug).
- **Global surfaces table without project scoping** — rejected: loses the ability to hold multiple host repos (forks, other platforms later).
- **Manual SQL row copy** — rejected: not a product path.

Supporting moves that make the flow real:

- `flavor` becomes a first-class `projects` column (import-behavior switch), replacing the view-state hack.
- A **hosts endpoint** feeds a host-tag picker in the panel (defaulted from the plugin's SDK range).
- A **rescan endpoint** populates surfaces from on-disk trees for any project — doubling as the backfill path for pre-feature imports.

## Architecture

Three orthogonal concerns, currently tangled in "flavor":

- **Import behavior** — what future imports write: version rows (plugin) or host surfaces (host). Gated by `projects.flavor`.
- **Compat lookup** — where the compat endpoint resolves surfaces: the project's designation (`host_project_id`), overridable per request. Not gated by flavor: any project with surfaces can serve as a host source.
- **Surface population** — normally a side effect of host import, but also possible post-hoc via rescan from persisted trees.

Resolution order for the host project in the compat endpoint: explicit `hostProject` query param → the project's `host_project_id` designation → same-project lookup (legacy behavior, preserved for compatibility and existing tests).

## Components

### 1. Schema — migration `0011_project_flavor_host.sql`

- `projects.flavor TEXT NOT NULL DEFAULT 'plugin' CHECK (flavor IN ('plugin','host'))`
- `projects.host_project_id INTEGER REFERENCES projects(id) ON DELETE SET NULL`
- Backfill: set `flavor='host'` for projects whose view-state doc carries `flavor:"host"` (via `json_extract` on the view-state table; confirm the doc column name in `0005_project_view_state.sql` during implementation).

### 2. Store (`app/src/store/`)

- `Project` struct and all list/get paths gain `flavor` and `host_project_id`.
- New ops: update flavor; set/clear designation (host project referenced by name at the API layer, resolved to id in the store).
- Rescan support: enumerate tree dirs under `trees_root/{project}`.

### 3. API (`app/src/api/`)

- `PATCH /api/projects/{name}` — body `{flavor?, hostProject?}` (`hostProject: null` clears the designation). Validation: flavor enum; target must exist and must not be the project itself. Resolution is single-hop (no transitive designation), so no cycle handling is needed. 404 on unknown project.
- `POST /api/projects` — gains optional `flavor` (default `plugin`) so the import flow can create host projects directly.
- `GET /api/projects` — `ProjectView` gains `flavor` and `hostProject` (name or null).
- `GET /api/projects/{name}/compat/hosts?version={label}` — resolves the host project (designation; optional `hostProject` param override) and returns `{sdkRange, hostProject, tags[], suggestedTag}`. `sdkRange` is derived exactly as the compat endpoint does today (plugin version tree → package.json → analyzer sdk_range pass). `suggestedTag`: highest tag satisfying the SDK range if range-satisfaction is cheaply available with existing deps, else highest tag.
- Compat endpoint — new optional `hostProject` param; the surface lookup resolves from the resolved host project instead of always the current one. `olderTag` semantics unchanged (rename derivation).
- `POST /api/projects/{name}/rescan` — for each tree dir under the project's trees root: run the host surface scan, upsert. Response: per-tag outcomes (`ok | missing_tree | scan_error`). Idempotent.

### 4. Importer (`app/src/importer/jobs.rs`)

- `detect_scan_store` reads `projects.flavor` (column) instead of the view-state doc. The view-state flavor key becomes dead data — left in place, never written or read again (no destructive cleanup).

### 5. UI (`app/ui/src/`)

- **compat-panel**: gains a host-tag `<select>` populated from the hosts endpoint; defaults to `suggestedTag`; `olderTag` = greatest tag strictly below the picked one (preserves the rename-derivation feature without a second picker). Empty states become reason-specific: no designation → "designate a host project in project settings"; designation without surfaces → "run rescan or import the host repo"; unknown version/tree → existing not-found handling. Panel keeps its self-fetching pattern (`requestReport`).
- **atlas-page**: stops passing the plugin label as `.tag`/`.olderTag`; the panel receives `.project` and `.version` only.
- **projects-page**: per-card settings action → dialog with flavor select + host-project select (candidates = all other projects, from the list endpoint). PATCH on save.
- **import dialog** (projects.controller `startImport`/`create`): flavor choice at project creation.
- **atlas-api.ts** (`app/ui/src/shared/services/`): wrappers for PATCH project, compat hosts, rescan.

## Data Flow

1. **Host import**: create project (flavor=host) → extract archive → `host_scan_store` → surfaces keyed `(project_id, tag)`; tree dir persists on disk.
2. **Plugin import**: unchanged → version rows + trees.
3. **Designate**: PATCH plugin project → `host_project_id` set.
4. **Compare**: panel opens → hosts endpoint (sdkRange from plugin tree; tags from designated host project; suggestedTag) → user picks or accepts default → compat endpoint (snapshot from plugin project, surface from host project, sdkRange) → `compat::check` → report → verdict badge + facet lists.
5. **Rescan/backfill**: POST rescan → scan each on-disk tree → upsert surfaces → per-tag report.

## Error Handling

- Structured 404 bodies with `reason` codes on the compat and hosts endpoints: `unknown_project`, `unknown_version`, `no_host_project`, `no_surface_for_tag`. The panel maps each reason to a specific hint.
- PATCH: 400 invalid flavor / unknown target name / self-designation; 404 unknown project.
- Rescan: never fails wholesale; per-tag outcomes. Missing tree dirs are reported, not fatal.
- Deleting a designated host project: `ON DELETE SET NULL` clears designations automatically; the panel then shows the "designate a host project" state.
- `sdkRange` null (plugin tree or package.json missing): suggestion falls back to highest tag; the report still renders (the engine accepts an optional range).

## Testing Strategy

- **Store**: migration backfill (view-state flavor → column), flavor/designation updates, rescan upserts, `ON DELETE SET NULL` behavior.
- **API**: PATCH validation matrix; hosts endpoint (with/without designation, suggestion logic); cross-project compat against a two-project fixture; legacy same-project fallback stays green; rescan outcomes.
- **UI**: picker defaulting and override, olderTag predecessor derivation, reason-specific empty states, settings dialog round-trip, atlas-page wiring.
- **Crate**: untouched; existing workspace tests must stay green (`cargo test` from repo root, `bun test` for the UI).

## Open Questions

- Exact view-state doc column name for the `json_extract` backfill (check `0005_project_view_state.sql`; trivial, resolve during planning).
- SDK-range satisfaction check for `suggestedTag`: reuse an existing semver helper if present in app deps; otherwise fall back to highest-tag-only and display the range as guidance. Decide during planning; do not add a new dependency for this.
- Whether `host_surfaces.sdk_range` (currently always NULL) should be populated during scans — deferred; not needed for this design (tags are semver-parseable).

## Grounding (key anchors)

- Projects schema: `app/src/store/migrations/0001_init.sql:7-11`; host surfaces: `0010_host_surfaces.sql` (UNIQUE(project_id, tag)).
- Flavor view-state read: `app/src/importer/jobs.rs:286-300`; PUT whitelist strips unknown keys: `app/src/api/view_state.rs:30-40, 106-118`.
- Same-project surface lookup: `app/src/api/compat.rs:49-76`; endpoint: `compat.rs:23-33, 105-107`; sdkRange derivation: `compat.rs:95-99`.
- Engine entry: `crates/analyzer/src/compat.rs:229-283`; report shape: `compat.rs:53-62`; olderTag → renames: `compat.rs:100-161`.
- Tree dir + reset semantics: `app/src/importer/jobs.rs:245, 416-418` (reset before extract; tree persists after success).
- Upsert semantics: `app/src/store/ops.rs:173-197`; `list_host_surfaces`: `ops.rs:200-215`.
- Projects API (create/list/delete only, no update): `app/src/api/projects.rs:30-37, 41-68, 79-94`; route registry: `app/src/routes.rs:36-51`.
- Panel: `app/ui/src/features/versions/components/compat-panel.ts:63-76, 190-227, 217-221`; wiring: `app/ui/src/pages/atlas-page.ts:103-119`; API client: `app/ui/src/shared/services/atlas-api.ts`; projects page/controller: `app/ui/src/pages/projects-page.ts:307-348`, `projects.controller.ts:187-213, 347-351`.
