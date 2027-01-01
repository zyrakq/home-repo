# harness-atlas: Separate Project and Platform Entities — Implementation Plan

**Goal:** Split the flavor-based `projects` entity into two entities (`projects` = plugins, `platforms` = platforms) end-to-end: OpenSpec change, SQLite migration v13, store ops, API routes, and the Lit frontend.

**Architecture:** Entity identity comes from the table and the route, not a field. `projects` keeps only plugin rows and gains `platform_id` (FK to `platforms`, ON DELETE SET NULL); a new `platforms` table receives the former flavor-host rows with ids preserved; `host_surfaces` (name-keyed, with dead columns) becomes `platform_surfaces` (id-keyed). Routes split into `/api/projects/*` and `/api/platforms/*`; import pipelines are chosen by the route, not by a stored flavor. The frontend splits `ProjectsController` into `ProjectsController` + `PlatformsController` and drops `ProjectFlavor` everywhere.

**Design:** `/home/archuser/projects/home-repo/thoughts/shared/designs/2026-12-27-harness-atlas-entity-separation-design.md`

**Repo root (all paths below are relative to it):**
`/home/archuser/projects/home-repo/collection/project-stack-collection/stacks/tools/harness-atlas`

---

## Planner Decisions (resolving the design's Open Questions)

1. **Compat route naming:** the info route becomes `GET /api/projects/{name}/compat/platform?version={label}` (singular, matching the response field `platform`). The check route stays `GET /api/projects/{name}/compat` with the query param `hostProject` renamed to `platform`.
2. **Platform settings seeding:** platforms are NOT seeded with display/colour settings. Settings routes are project-scoped and platforms never fetch them (verified: `api/display_settings.rs` / `api/colour_settings.rs` only resolve projects). No seeding code is added.
3. **Dead columns:** `sdk_range` is only ever written NULL (`ops.rs:217`) and `config_json`/`conditional_json`/`browser_json` only `'[]'` (`ops.rs:221-223`); the list query (`ops.rs:236-239`) never reads the three JSON dead columns. Task 2.1 re-verifies with grep before the migration drops them.
4. **Grid-card `/atlas/{name}` navigation:** out of scope, left as is. Flagged for a follow-up change.
5. **Legacy platform version rows:** host projects imported before migration 0011 have `versions` rows (source trees) that the rescan feature needs. Migration 0013 rebuilds `versions` WITHOUT its FK to `projects` so those rows survive under platform ids; rescan reads them via new platform-scoped store ops. Fresh platform imports store no version rows (surface pipeline only), so rescan simply returns an empty result list for them.
6. **OpenSpec change id:** `separate-platform-entity` (active changes use short kebab names).
7. **NO git commits anywhere.** The `Commit:` lines in tasks are message suggestions for the user only.

---

## Dependency Graph

```
Batch 1 (parallel): 1.1, 1.2, 1.3, 1.4, 1.5        [OpenSpec artifacts - no deps]
Batch 2 (parallel): 2.1, 2.2                       [migration SQL + store seam]
Batch 3:            3.1                            [sqlite impl - depends 2.1, 2.2]
Batch 4 (parallel): 4.1..4.7                       [API + importer - depends 2.2/3.1]
Batch 5:            5.1                            [backend gate - depends batch 4]
Batch 6 (parallel): 6.1, 6.2                       [frontend types + api client]
Batch 7 (parallel): 7.1..7.8                       [frontend components - depends 6.x]
Batch 8:            8.1                            [projects-page composition - depends 7.x]
Batch 9 (parallel): 9.1, 9.2                       [frontend gate + full gate]
```

---

## Batch 1: OpenSpec Change Artifacts (parallel — 5 implementers)

All five files are new, independent, and follow the conventions of
`openspec/changes/add-projects-page/` (proposal/design/tasks) and
`openspec/changes/add-edge-display-modes/specs/display-settings/spec.md`
(delta layout: `# Spec Delta`, ADDED/MODIFIED/REMOVED Requirements
sections, `#### Scenario:` blocks).

### Task 1.1: OpenSpec proposal
**File:** `openspec/changes/separate-platform-entity/proposal.md`
**Test:** none
**Depends:** none

Content: the full proposal markdown below.

```markdown
# Proposal: separate-platform-entity

## Why

harness-atlas manages two business entities — plugin projects ("Projects")
and platforms ("Platforms") — but the backend models them as one `projects`
table with a `flavor` column and a self-referencing `host_project_id`
designation. Consequences today:

- The project-settings platform picker is populated from the unfiltered
  project list, so it offers plugin projects as platforms.
- Nothing validates that a designation targets a platform: compat keeps a
  legacy "same project" fallback, rescan runs on any project, and import
  jobs dispatch on a stored flavor instead of at the API layer.
- The frontend keeps one controller collection with flavor getters and one
  shared entity model (`ProjectView` with `flavor`).
- Vocabulary is split-brained: the UI says "platform", the code says `host`.

## What Changes

- Storage: `projects` keeps plugin rows only; a new `platforms` table
  receives the former host rows (ids preserved); `projects.platform_id`
  (FK to `platforms`, ON DELETE SET NULL) replaces `flavor` +
  `host_project_id`; `host_surfaces` (name-keyed, dead columns) becomes
  `platform_surfaces` (id-keyed). One-way migration v12 to v13.
- API: route roots `/api/projects` (plugins) and `/api/platforms`
  (platforms). Rescan exists only under `/api/platforms/{name}`; imports
  exist under both roots and the route alone picks the pipeline. Compat
  drops the same-project fallback; `hostProject` becomes `platform`.
- Store: `ProjectFlavor` deleted; per-entity ops for projects and
  platforms; host-to-platform rename across the codebase.
- Frontend: `ProjectsController` split into `ProjectsController` +
  `PlatformsController`; `ProjectFlavor` deleted; the settings picker reads
  platforms only; the import dialog takes an entity instead of
  `fixedFlavor`; shared presentational components take `projects`/
  `platforms` props.
- Localization: renamed strings updated; the mistranslated rescan label
  «Проверить версии» is corrected to «Пересканировать версии».

## Capabilities Affected

- `project-store` (delta spec in this change)
- `project-import` (delta spec in this change)

## Out of Scope

- Grid-card navigation of platforms to `/atlas/{name}` (unchanged; flagged
  for a follow-up change).
- Platform PATCH/rename (YAGNI — nothing to edit today).
```

**Verify:** file exists; wording matches the design doc's Problem Statement.
**Commit:** `docs(openspec): propose separate-platform-entity change`

### Task 1.2: OpenSpec design
**File:** `openspec/changes/separate-platform-entity/design.md`
**Test:** none
**Depends:** none

```markdown
# Design: separate-platform-entity

## Context

One `projects` table with `flavor` ('plugin' | 'host', migration 0011) and
`host_project_id` models both entities. `host_surfaces` (migration 0010) is
keyed by project NAME and carries four dead columns. The UI already speaks
"Platforms"; the code speaks "host".

## Goals / Non-Goals

- Goals: hard entity boundary in storage, API and frontend; validated
  designations; route-scoped pipelines and 404s; host-to-platform rename.
- Non-Goals: platform PATCH/rename; API versioning (clean break allowed);
  changing grid-card `/atlas/{name}` navigation.

## Migration (0013, one-way, LATEST_SCHEMA_VERSION = 13)

1. CREATE TABLE platforms (id INTEGER PRIMARY KEY, name TEXT NOT NULL
   UNIQUE, created_at TEXT NOT NULL).
2. INSERT INTO platforms SELECT id, name, created_at FROM projects WHERE
   flavor = 'host' — ids preserved.
3. Rebuild `projects` without `flavor`/`host_project_id`, adding
   `platform_id INTEGER REFERENCES platforms(id) ON DELETE SET NULL`,
   copying `host_project_id` for the surviving (plugin) rows.
4. Rebuild `versions` without REFERENCES projects(id) so legacy platform
   trees (pre-0011 host imports) stay reachable by the platform rescan.
5. CREATE TABLE platform_surfaces keyed by `platform_id` (UNIQUE
   (platform_id, tag), ON DELETE CASCADE) with only the live columns
   (tools/events/hooks); copy from `host_surfaces` resolving the stored
   project NAME to `platforms.id` via an inner join (orphan surfaces of
   renamed projects are dropped — this fixes the rename-orphan bug).
6. DROP TABLE host_surfaces. Dead columns (`sdk_range`, `config_json`,
   `conditional_json`, `browser_json`) disappear with the table;
   grep-verify no readers before running.

## Store seam (store/ops.rs)

- `ProjectFlavor` deleted. `Project { id, name, created_at,
  platform_id: Option<i64> }`. New `Platform { id, name, created_at }`.
  `HostSurfaceRow` becomes `PlatformSurfaceRow { id, platform_id: i64,
  tag, tools, events, hooks, created_at }`.
- Trait: `create_project` (plugin-only), `set_project_platform(name,
  Option<platform_name>)` (unknown platform is NotFound), `list_projects`,
  `get_project`, `delete_project`; `create_platform`, `list_platforms`,
  `get_platform`, `delete_platform` (removes versions rows + trees;
  surfaces cascade); `upsert_platform_surface(platform_name, surface)`,
  `list_platform_surfaces(platform_name)`; platform-scoped version reads
  `list_platform_versions` / `get_platform_version` for the rescan.
- `create_project_with_flavor`, `set_project_flavor`,
  `set_project_designation` are removed.

## API

- `/api/projects`: GET (plugins only, `{id, name, createdAt, platform}`),
  POST `{name}`, PATCH `{platform?: string | null}` (absent keeps, null
  clears, unknown platform is 404 `unknown_platform`), DELETE.
- `/api/platforms` (new `api/platforms.rs`): GET, POST `{name}`, DELETE,
  POST `{name}/rescan` (moved from `api/rescan.rs`; reason
  `unknown_platform`). No PATCH.
- `/api/projects/{name}/imports/archive|git` AND
  `/api/platforms/{name}/imports/archive|git`: the route picks the
  pipeline; the job carries an `ImportEntity` instead of reading a flavor.
- Compat: `GET /api/projects/{name}/compat?version&tag&olderTag&platform`
  (explicit platform, then designation; same-project fallback removed; no
  designation is 404 reason `no_platform`); `GET
  /api/projects/{name}/compat/platform?version` returns
  `{sdkRange, platform, tags, suggestedTag}`.
- Shared infra untouched: `/api/health`, `/api/kinds`, `/api/jobs/*`,
  `/api/git-refs`, global defaults.

## Frontend

- `ProjectFlavor` deleted; `ProjectView {id, name, createdAt, platform}`;
  new `PlatformView {id, name, createdAt}`; compat view renamed with a
  `platform` field.
- `ProjectsController` (projects) + `PlatformsController` (platforms); no
  flavor getters. The settings picker reads `PlatformsController.platforms`;
  "None (same project)" becomes "None".
- Import dialog: `fixedFlavor` becomes an `entity` prop; options "Project
  (scan versions)" / "Platform (store platform surfaces)" (no "Plugin"
  word in labels); heading "Add platform" for the platform entity.
- Shared presentational components (`projects-layout`, `projects-grid`,
  `projects-sidebar`) take `projects`/`platforms` props.
- Localization: renamed strings; «Проверить версии» becomes
  «Пересканировать версии».

## Risks / Trade-offs

- One-way migration; downgrade stays refused (`DowngradeRefused`).
- Legacy platform version rows survive only because `versions` loses its
  FK; accepted (internal tool, rescan needs the trees).
- Orphan name-keyed surfaces are dropped by the inner join; intended fix.

## Migration Plan

Ship 0013 with the store split in the same change; no dual-running.
```

**Verify:** file exists; consistent with proposal and the design doc.
**Commit:** `docs(openspec): design separate-platform-entity change`

### Task 1.3: OpenSpec tasks
**File:** `openspec/changes/separate-platform-entity/tasks.md`
**Test:** none
**Depends:** none

```markdown
# Tasks: separate-platform-entity

## 1. OpenSpec artifacts

- [ ] 1.1 Proposal, design, tasks and delta specs written (this change).

## 2. Store

- [ ] 2.1 Migration `0013_platform_entities.sql`; grep-verify dead columns
      have no readers.
- [ ] 2.2 `store/ops.rs`: delete `ProjectFlavor`; `Project.platform_id`;
      `Platform`; `PlatformSurfaceRow`; per-entity trait ops; MockStore.
- [ ] 2.3 `store/sqlite.rs`: implement the new seam; `LATEST_SCHEMA_VERSION
      = 13`; migration test (v12 fixture to v13 assertions).

## 3. API

- [ ] 3.1 `api/projects.rs`: flavor-free wire types; PATCH `{platform}`;
      `unknown_platform` 404.
- [ ] 3.2 `api/platforms.rs` (new): CRUD + rescan (moved from
      `api/rescan.rs`).
- [ ] 3.3 `api/compat.rs`: `platform` param; `/compat/platform` info
      route; `no_platform`; fallback removed.
- [ ] 3.4 `api/jobs.rs`: import routes under both roots; entity kind from
      the route.
- [ ] 3.5 `importer/jobs.rs`: dispatch on `ImportEntity`; host-to-platform
      rename.
- [ ] 3.6 `api/mod.rs` + `routes.rs`: register `platforms`, drop `rescan`.
- [ ] 3.7 Backend green: `just check`, then `just test`.

## 4. Frontend

- [ ] 4.1 `shared/types/atlas.ts`: drop `ProjectFlavor`; `PlatformView`;
      renamed compat view.
- [ ] 4.2 `shared/services/atlas-api.ts`: per-entity functions.
- [ ] 4.3 `pages/projects.controller.ts` + new
      `pages/platforms.controller.ts`.
- [ ] 4.4 `pages/projects/projects-layout.ts`, `projects-grid.ts`,
      `projects-sidebar.ts`: `projects`/`platforms` props.
- [ ] 4.5 `features/import/import-dialog.ts`: entity prop.
- [ ] 4.6 `features/versions/components/compat-panel.ts`: renamed API +
      `no_platform`.
- [ ] 4.7 `pages/projects-page.ts`: compose both controllers; picker from
      platforms; "None"; platform rescan.
- [ ] 4.8 Localization: `app/ui/xliff/ru.xlf` + message sources.
- [ ] 4.9 Frontend green: `bun test` from `app/ui`; then full `just test`.
```

**Verify:** file exists; checklist mirrors this plan's batches.
**Commit:** `docs(openspec): task list for separate-platform-entity`

### Task 1.4: Delta spec — project-store
**File:** `openspec/changes/separate-platform-entity/specs/project-store/spec.md`
**Test:** none
**Depends:** none

```markdown
# Spec Delta: project-store

## ADDED Requirements

### Requirement: Platform entity storage
The store SHALL persist platforms in a dedicated `platforms` table
(`id`, `name` unique, `created_at`) and SHALL NOT store platform rows in
`projects`.

#### Scenario: A platform is created
- **WHEN** a platform is created with a unique name
- **THEN** a `platforms` row exists with a preserved-style integer id and
  an RFC 3339 `created_at`

#### Scenario: Duplicate platform name
- **WHEN** a platform is created with an existing name
- **THEN** the store reports a `Conflict`

### Requirement: Project-to-platform designation
The store SHALL store a project's platform designation as
`projects.platform_id` (FK to `platforms(id)` ON DELETE SET NULL) and
SHALL validate the target against `platforms`.

#### Scenario: Designating an existing platform
- **WHEN** a project's platform is set to an existing platform name
- **THEN** `platform_id` references that platform row

#### Scenario: Designating an unknown platform
- **WHEN** a project's platform is set to a name that is not a platform
- **THEN** the store reports `NotFound` with entity `platform`

#### Scenario: Clearing the designation
- **WHEN** the designation is cleared
- **THEN** `platform_id` is NULL

#### Scenario: Deleting the designated platform
- **WHEN** a designated platform is deleted
- **THEN** the referencing projects' `platform_id` becomes NULL

### Requirement: Platform surfaces keyed by platform id
The store SHALL persist platform surfaces in `platform_surfaces` keyed by
`platform_id` (UNIQUE per (platform, tag)) with only live columns
(tools/events/hooks), and SHALL NOT keep name-keyed `host_surfaces`.

#### Scenario: Upserting a surface
- **WHEN** a surface is upserted for a (platform, tag) pair
- **THEN** one row exists for that pair, keyed by the platform's id

#### Scenario: Deleting a platform
- **WHEN** a platform with surfaces is deleted
- **THEN** its surface rows are removed by cascade

## MODIFIED Requirements

### Requirement: Project rows are plugin rows
The `projects` table SHALL contain plugin projects only; it SHALL NOT have
`flavor` or `host_project_id` columns.

#### Scenario: Listing projects
- **WHEN** projects are listed
- **THEN** only plugin rows are returned, each with an optional platform
  designation

## REMOVED Requirements

### Requirement: Project flavor
**Reason:** entities are separated; flavor is replaced by table identity
plus route scope.

### Requirement: Name-keyed host surfaces
**Reason:** replaced by id-keyed `platform_surfaces` (fixes the
rename-orphan bug; dead columns dropped).
```

**Verify:** file exists; follows the delta conventions of `add-edge-display-modes`.
**Commit:** `docs(openspec): project-store delta for separate-platform-entity`

### Task 1.5: Delta spec — project-import
**File:** `openspec/changes/separate-platform-entity/specs/project-import/spec.md`
**Test:** none
**Depends:** none

```markdown
# Spec Delta: project-import

## ADDED Requirements

### Requirement: Route-determined import pipeline
Import endpoints SHALL exist under both `/api/projects/{name}/imports/*`
and `/api/platforms/{name}/imports/*`; the route alone SHALL determine the
pipeline (project route: version scan; platform route: platform-surface
scan). Jobs SHALL NOT read a stored flavor.

#### Scenario: Importing under a project route
- **WHEN** an archive/git import is posted to a project route
- **THEN** the job scans the tree into a stored version

#### Scenario: Importing under a platform route
- **WHEN** an archive/git import is posted to a platform route
- **THEN** the job scans the tree into a `platform_surfaces` row keyed by
  the label as tag

#### Scenario: Unknown entity name
- **WHEN** an import is posted for a name missing from the route's entity
  table
- **THEN** the job fails with the existing unknown-entity reason, scoped
  to that entity

## MODIFIED Requirements

### Requirement: Rescan is platform-scoped
The rescan operation SHALL exist only as `POST /api/platforms/{name}/rescan`
and SHALL re-scan every stored version tree of the platform, upserting
surfaces per tag; the project rescan route SHALL NOT exist.

#### Scenario: Rescan of an unknown platform
- **WHEN** a rescan is posted for a name that is not a platform
- **THEN** the response is 404 with reason `unknown_platform`

#### Scenario: Rescan reports per-tag outcomes
- **WHEN** a rescan runs over a platform's stored trees
- **THEN** each tag reports `ok`, `missing_tree` or `scan_error`
  individually and the request never fails wholesale
```

**Verify:** file exists; matches the design's import/rescan contract.
**Commit:** `docs(openspec): project-import delta for separate-platform-entity`

---

## Batch 2: Migration + Store Seam (parallel — 2 implementers)

### Task 2.1: Migration 0013
**File:** `app/src/store/migrations/0013_platform_entities.sql` (new)
**Test:** none here (the migration test lives in Task 3.1)
**Depends:** none

**Pre-step (mandatory, per design):** grep-verify the dead columns have no
readers before this migration ships:

```bash
cd app/src && grep -rn "sdk_range\|config_json\|conditional_json\|browser_json" \
  --include="*.rs" . | grep -v migrations
```

Expected: only `store/ops.rs` writes (`upsert_host_surface` binds
`Option::<String>::None` / `"[]"`) and the SELECT alias list in
`list_host_surfaces` reads `sdk_range`. Both are rewritten in Tasks 2.2/3.1,
so the columns are dead after this change lands. If any OTHER reader is
found, STOP and report.

```sql
-- 0013_platform_entities.sql
--
-- Split the flavor-based `projects` entity into two entities:
--
--   projects           plugin projects only (no flavor / host_project_id);
--                      gains platform_id (FK -> platforms, ON DELETE SET NULL)
--   platforms          the former host rows, ids preserved
--   platform_surfaces  host_surfaces re-keyed by platform id (fixes the
--                      rename-orphan bug of name-keyed host_surfaces);
--                      dead columns dropped
--   versions           FK to projects dropped so legacy platform trees
--                      (imported before flavor existed) stay reachable by
--                      the platform rescan
--
-- Forward-only: no down migration.

CREATE TABLE platforms (
    id         INTEGER PRIMARY KEY,
    name       TEXT NOT NULL UNIQUE,
    created_at TEXT NOT NULL
);

-- Move host rows out of projects, ids preserved.
INSERT INTO platforms (id, name, created_at)
    SELECT id, name, created_at
      FROM projects
     WHERE flavor = 'host';

-- Rebuild projects without flavor/host_project_id, with platform_id.
CREATE TABLE projects_new (
    id          INTEGER PRIMARY KEY,
    name        TEXT NOT NULL UNIQUE,
    created_at  TEXT NOT NULL,
    platform_id INTEGER REFERENCES platforms(id) ON DELETE SET NULL
);

INSERT INTO projects_new (id, name, created_at, platform_id)
    SELECT id, name, created_at, host_project_id
      FROM projects
     WHERE flavor <> 'host';

DROP TABLE projects;
ALTER TABLE projects_new RENAME TO projects;

-- Rebuild versions without the FK to projects. Rows are untouched:
-- legacy platform trees keep their version rows (rescan reads them).
CREATE TABLE versions_new (
    id          INTEGER PRIMARY KEY,
    project_id  INTEGER NOT NULL,
    label       TEXT NOT NULL,
    source      TEXT NOT NULL,
    sort_key    TEXT NOT NULL,
    snapshot_json TEXT NOT NULL,
    source_tree TEXT NOT NULL,
    created_at  TEXT NOT NULL,
    UNIQUE (project_id, label)
);

INSERT INTO versions_new (id, project_id, label, source, sort_key,
                          snapshot_json, source_tree, created_at)
    SELECT id, project_id, label, source, sort_key,
           snapshot_json, source_tree, created_at
      FROM versions;

DROP TABLE versions;
ALTER TABLE versions_new RENAME TO versions;

-- Surfaces re-keyed by platform id; only the live columns survive.
-- host_surfaces.project_id stores the project NAME, so resolve it
-- against platforms by name; orphans (renamed-away projects) are dropped.
CREATE TABLE platform_surfaces (
    id          TEXT PRIMARY KEY,
    platform_id INTEGER NOT NULL REFERENCES platforms(id) ON DELETE CASCADE,
    tag         TEXT NOT NULL,
    tools_json  TEXT NOT NULL,
    events_json TEXT NOT NULL,
    hooks_json  TEXT NOT NULL,
    created_at  TEXT NOT NULL,
    UNIQUE (platform_id, tag)
);

INSERT INTO platform_surfaces (id, platform_id, tag, tools_json,
                               events_json, hooks_json, created_at)
    SELECT hs.id, p.id, hs.tag, hs.tools_json, hs.events_json,
           hs.hooks_json, hs.created_at
      FROM host_surfaces hs
      JOIN platforms p ON p.name = hs.project_id;

DROP TABLE host_surfaces;

CREATE INDEX idx_platform_surfaces_platform
    ON platform_surfaces (platform_id, tag);
```

**Executor note:** before writing this file, read
`app/src/store/migrations/0001_init.sql` and copy the EXACT `versions`
column list from it (the sketch above must match the real schema; adjust
column names/order if the real table differs). Same for `projects` columns
in the `projects_new` rebuild — keep every column that exists in the real
v12 schema except `flavor`/`host_project_id`.

**Verify:** the SQL file parses (validated by the Task 3.1 migration test;
`cargo check` may still fail on other files at this point).
**Commit:** `feat(store): add migration 0013 splitting platform entities`

### Task 2.2: Store seam rewrite
**File:** `app/src/store/ops.rs`
**Test:** the file's own `#[cfg(test)]` / `test_support` module (MockStore) — updated in this task; full verification in Task 3.1/5.1
**Depends:** none (defines the seam everything else compiles against)

Changes (surgical; keep everything not listed):

1. **Delete** the `ProjectFlavor` enum and its impl (lines ~37-61).

2. **Replace** the `Project` struct and add `Platform`:

```rust
/// A stored project row (plugin entity).
#[derive(Debug, Clone, PartialEq, Eq, sqlx::FromRow)]
pub struct Project {
    pub id: i64,
    pub name: String,
    pub created_at: String,
    /// Row id of the designated platform (`platforms.id`), when this
    /// project checks against a platform's surfaces.
    pub platform_id: Option<i64>,
}

/// A stored platform row.
#[derive(Debug, Clone, PartialEq, Eq, sqlx::FromRow)]
pub struct Platform {
    pub id: i64,
    pub name: String,
    pub created_at: String,
}
```

3. **Replace** `HostSurfaceRow` and the two free functions
   (`upsert_host_surface`, `list_host_surfaces`):

```rust
// --- Platform surfaces ---

/// A stored platform-surface row: the extracted platform facet of one
/// tag, one row per (platform, tag). The JSON columns mirror analyzer's
/// `HostSurfaceData` lists.
#[derive(Debug, Clone, Serialize, sqlx::FromRow)]
#[serde(rename_all = "camelCase")]
pub struct PlatformSurfaceRow {
    pub id: String,
    pub platform_id: i64,
    pub tag: String,
    #[sqlx(json)]
    pub tools: Vec<String>,
    #[sqlx(json)]
    pub events: Vec<String>,
    #[sqlx(json)]
    pub hooks: Vec<String>,
    pub created_at: String,
}

/// Insert or replace the platform surface for one (platform, tag) pair.
pub async fn upsert_platform_surface(
    pool: &SqlitePool,
    platform_id: i64,
    surface: &HostSurfaceData,
) -> Result<(), StoreError> {
    sqlx::query(
        "INSERT OR REPLACE INTO platform_surfaces \
         (id, platform_id, tag, tools_json, events_json, hooks_json, created_at) \
         VALUES (?, ?, ?, ?, ?, ?, ?)",
    )
    .bind(uuid::Uuid::new_v4().to_string())
    .bind(platform_id)
    .bind(&surface.tag)
    .bind(serde_json::to_string(&surface.tools)?)
    .bind(serde_json::to_string(&surface.events)?)
    .bind(serde_json::to_string(&surface.hooks)?)
    .bind(now_rfc3339())
    .execute(pool)
    .await?;
    Ok(())
}

/// List the platform surfaces of a platform, ordered by tag.
pub async fn list_platform_surfaces(
    pool: &SqlitePool,
    platform_id: i64,
) -> Result<Vec<PlatformSurfaceRow>, StoreError> {
    let rows = sqlx::query_as::<_, PlatformSurfaceRow>(
        "SELECT id, platform_id, tag, \
         tools_json AS tools, events_json AS events, hooks_json AS hooks, \
         created_at \
         FROM platform_surfaces WHERE platform_id = ? ORDER BY tag",
    )
    .bind(platform_id)
    .fetch_all(pool)
    .await?;
    Ok(rows)
}
```

   Note: `analyzer::opencode::HostSurfaceData` keeps its name for now —
   the analyzer-crate rename (`scan_host_surface` to
   `scan_platform_surface`, `HostSurfaceData` to `PlatformSurfaceData`) is
   attempted ONLY in Task 4.5 if it is mechanical; otherwise analyzer
   names stay and the final report notes the deferral.

4. **Rewrite the trait head** (replace `create_project`,
   `create_project_with_flavor`, `set_project_flavor`,
   `set_project_designation`):

```rust
    /// Create a plugin project; a duplicate name is a conflict.
    async fn create_project(&self, name: &str) -> Result<Project, StoreError>;

    /// Set (or clear) the project's designated platform by NAME.
    /// `Some(platform_name)` resolves the target row against `platforms`
    /// (unknown -> NotFound with entity `platform`); `None` clears.
    /// Returns the updated project.
    async fn set_project_platform(
        &self,
        name: &str,
        platform: Option<&str>,
    ) -> Result<Project, StoreError>;
```

5. **Add platform ops** to the trait (after `delete_project`):

```rust
    /// All platforms, ordered by name.
    async fn list_platforms(&self) -> Result<Vec<Platform>, StoreError>;

    /// One platform by name; missing names are not found.
    async fn get_platform(&self, name: &str) -> Result<Platform, StoreError>;

    /// Create a platform; a duplicate name is a conflict.
    async fn create_platform(&self, name: &str) -> Result<Platform, StoreError>;

    /// Delete a platform: its surfaces cascade; its legacy version rows
    /// and extracted source trees are removed like a project delete.
    /// Missing platforms are not found.
    async fn delete_platform(&self, name: &str) -> Result<(), StoreError>;

    /// Insert or replace the platform surface for one (platform, tag)
    /// pair, resolving the platform by name.
    async fn upsert_platform_surface(
        &self,
        platform_name: &str,
        surface: &HostSurfaceData,
    ) -> Result<(), StoreError>;

    /// List the platform surfaces of a platform (by name), ordered by tag.
    async fn list_platform_surfaces(
        &self,
        platform_name: &str,
    ) -> Result<Vec<PlatformSurfaceRow>, StoreError>;

    /// Version summaries stored under a platform id (legacy rows from
    /// pre-flavor host imports; fresh platforms have none), semver-first.
    async fn list_platform_versions(
        &self,
        platform_name: &str,
    ) -> Result<Vec<VersionSummary>, StoreError>;

    /// One version row stored under a platform id (for the rescan).
    async fn get_platform_version(
        &self,
        platform_name: &str,
        label: &str,
    ) -> Result<Version, StoreError>;
```

6. **Update `test_support::MockStore`** (same file, `mod test_support`):
   drop flavor fields; add a `platforms: BTreeMap<String, Platform>` and a
   `surfaces: BTreeMap<String, Vec<PlatformSurfaceRow>>` keyed by platform
   name; store designations as `platform_id` resolved at set-time (unknown
   platform name at set-time returns
   `StoreError::NotFound { entity: "platform", key }`). `delete_platform`
   removes the platform, its surfaces, its versions entries and clears
   `platform_id` of projects whose `platform_id == deleted.id` (mirrors
   the SQLite `ON DELETE SET NULL`). Versions: keep the existing
   per-name version map and let `list_platform_versions` /
   `get_platform_version` read the SAME map (legacy rows are keyed by the
   platform's name in tests). Keep every other MockStore method's
   behaviour identical.

7. **Fix all in-file uses**: any doc-comments mentioning flavor/host are
   reworded to platform terms; remove now-unused imports.

**Verify:** `cargo check -p app` — expected to fail in `sqlite.rs`/`api/*`
(consumers not yet updated); the file itself must be internally consistent
(rustc errors only in OTHER modules).
**Commit:** `feat(store): split StoreOps seam into project and platform entities`

---

## Batch 3: SQLite Implementation (1 implementer)

### Task 3.1: SQLite backend
**File:** `app/src/store/sqlite.rs`
**Test:** the file's inline `#[cfg(test)]` tests (updated + new migration test)
**Depends:** 2.1, 2.2

Changes:

1. `pub const LATEST_SCHEMA_VERSION: i64 = 13;`

2. Raw row structs: `ProjectRow { id, name, created_at, platform_id:
   Option<i64> }` (drop `flavor`/`host_project_id`); new
   `PlatformRow { id, name, created_at }`; `from_row` maps `Project`
   without flavor.

3. `create_project`: `INSERT INTO projects (name, created_at) VALUES (?, ?)`;
   returns `Project { platform_id: None, .. }`.

4. Replace `set_project_flavor` + `set_project_designation` with:

```rust
    async fn set_project_platform(
        &self,
        name: &str,
        platform: Option<&str>,
    ) -> Result<Project, StoreError> {
        let project = self.get_project(name).await?;
        let platform_id = match platform {
            None => None,
            Some(platform_name) => {
                let platform = self.get_platform(platform_name).await.map_err(|_| {
                    StoreError::NotFound {
                        entity: "platform",
                        key: platform_name.to_string(),
                    }
                })?;
                Some(platform.id)
            }
        };
        sqlx::query("UPDATE projects SET platform_id = ? WHERE id = ?")
            .bind(platform_id)
            .bind(project.id)
            .execute(&self.pool)
            .await?;
        self.get_project(name).await
    }
```

5. Platform ops (mirror the project ops' SQL style):

```rust
    async fn list_platforms(&self) -> Result<Vec<Platform>, StoreError> {
        Ok(sqlx::query_as::<_, PlatformRow>(
            "SELECT id, name, created_at FROM platforms ORDER BY name",
        )
        .fetch_all(&self.pool)
        .await?
        .into_iter()
        .map(|row| Platform { id: row.id, name: row.name, created_at: row.created_at })
        .collect())
    }

    async fn get_platform(&self, name: &str) -> Result<Platform, StoreError> {
        let row = sqlx::query_as::<_, PlatformRow>(
            "SELECT id, name, created_at FROM platforms WHERE name = ?",
        )
        .bind(name)
        .fetch_optional(&self.pool)
        .await?
        .ok_or_else(|| StoreError::NotFound {
            entity: "platform",
            key: name.to_string(),
        })?;
        Ok(Platform { id: row.id, name: row.name, created_at: row.created_at })
    }

    async fn create_platform(&self, name: &str) -> Result<Platform, StoreError> {
        let created_at = super::ops::now_rfc3339();
        let result = sqlx::query("INSERT INTO platforms (name, created_at) VALUES (?, ?)")
            .bind(name)
            .bind(&created_at)
            .execute(&self.pool)
            .await
            .map_err(|error| match error {
                sqlx::Error::Database(db) if db.is_unique_violation() => {
                    StoreError::Conflict { entity: "platform", key: name.to_string() }
                }
                other => StoreError::Internal(other),
            })?;
        Ok(Platform { id: result.last_insert_rowid(), name: name.to_string(), created_at })
    }

    async fn delete_platform(&self, name: &str) -> Result<(), StoreError> {
        let platform = self.get_platform(name).await?;
        // Legacy version rows + trees (surfaces cascade in SQL).
        let versions = sqlx::query("SELECT source_tree FROM versions WHERE project_id = ?")
            .bind(platform.id)
            .fetch_all(&self.pool)
            .await?;
        sqlx::query("DELETE FROM versions WHERE project_id = ?")
            .bind(platform.id)
            .execute(&self.pool)
            .await?;
        sqlx::query("DELETE FROM platforms WHERE id = ?")
            .bind(platform.id)
            .execute(&self.pool)
            .await?;
        for row in &versions {
            let tree: String = row.get("source_tree");
            // Reuse the exact tree-cleanup helper `delete_project` uses
            // (grep `source_tree` cleanup in the existing `delete_project`
            // impl and call THAT helper here instead of inventing one).
        }
        Ok(())
    }
```

6. Surface ops resolve name to id then call the free functions:

```rust
    async fn upsert_platform_surface(
        &self,
        platform_name: &str,
        surface: &HostSurfaceData,
    ) -> Result<(), StoreError> {
        let platform = self.get_platform(platform_name).await?;
        super::ops::upsert_platform_surface(&self.pool, platform.id, surface).await
    }

    async fn list_platform_surfaces(
        &self,
        platform_name: &str,
    ) -> Result<Vec<PlatformSurfaceRow>, StoreError> {
        let platform = self.get_platform(platform_name).await?;
        super::ops::list_platform_surfaces(&self.pool, platform.id).await
    }

    async fn list_platform_versions(
        &self,
        platform_name: &str,
    ) -> Result<Vec<VersionSummary>, StoreError> {
        let platform = self.get_platform(platform_name).await?;
        Ok(sqlx::query_as::<_, VersionSummary>(
            "SELECT label, source, created_at FROM versions \
             WHERE project_id = ? \
             ORDER BY sort_key DESC, created_at DESC",
        )
        .bind(platform.id)
        .fetch_all(&self.pool)
        .await?)
    }

    async fn get_platform_version(
        &self,
        platform_name: &str,
        label: &str,
    ) -> Result<Version, StoreError> {
        let platform = self.get_platform(platform_name).await?;
        sqlx::query_as::<_, Version>(
            "SELECT id, project_id, label, source, sort_key, source_tree, created_at \
             FROM versions WHERE project_id = ? AND label = ?",
        )
        .bind(platform.id)
        .bind(label)
        .fetch_optional(&self.pool)
        .await?
        .ok_or_else(|| StoreError::NotFound {
            entity: "version",
            key: format!("{platform_name}@{label}"),
        })
    }
```

   (Match the exact ORDER BY / error shapes the existing
   `list_versions`/`get_version` use — copy them.)

7. **Delete** the old `upsert_host_surface`/`list_host_surfaces` call
   sites and the `migration_0011_backfills_flavor_from_view_state` test.

8. **Update** the inline tests:
   `create_project_with_flavor_persists_flavor` becomes
   `create_project_defaults_to_no_platform`;
   `deleting_the_host_project_clears_designations` becomes
   `deleting_the_designated_platform_clears_designations` (create platform
   plus project, designate, delete platform, assert `platform_id` is None).

9. **New migration test** (follow the rewind pattern of the existing
   migration tests in this file — they show exactly how to replay
   migrations manually):

```rust
    #[tokio::test]
    async fn migration_0013_moves_host_rows_and_rekeys_surfaces() {
        // Build a store (runs to v13), then fabricate a v12 database:
        // DELETE FROM _sqlx_migrations WHERE version = 13; drop the v13
        // objects; replay 0010-0012 SQL manually; close.
        // Seed:
        //   projects: (1, 'demo', flavor 'plugin'), (2, 'plat', flavor 'host')
        //   host_project_id of demo = 2
        //   versions: one row for project 2 (legacy host tree)
        //   host_surfaces: name-keyed rows with project_id = 'plat'
        //     tags 'v1.0.0'/'v2.0.0' + one orphan row project_id = 'gone'
        // Reopen: migration 0013 runs. Assert:
        //   - platforms = [(2, 'plat', ...)] (id preserved)
        //   - projects = [(1, 'demo', platform_id = Some(2))] (no flavor col)
        //   - versions row for project_id = 2 survives (FK dropped)
        //   - platform_surfaces keyed by platform_id = 2 with both tags,
        //     tools/events/hooks intact; orphan 'gone' surface dropped
        //   - PRAGMA user_version = 13
    }
```

**Verify:** `just check` — if `cargo check` fails ONLY in `app/src/api/*`
or `importer/jobs.rs`, that is acceptable at this task's boundary;
everything under `app/src/store/` must be clean.
**Commit:** `feat(store): implement platform entities in SQLite with migration 0013`

---

## Batch 4: API + Importer (parallel — 7 implementers)

All tasks depend on Batch 2/3 (the new seam). They are mutually
independent except 4.6/4.7 which wire modules together.

### Task 4.1: Project routes
**File:** `app/src/api/projects.rs`
**Test:** the file's inline tests (updated)
**Depends:** 2.2, 3.1

1. Wire types:

```rust
/// A project as rendered to API clients.
#[derive(Debug, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct ProjectView {
    pub id: i64,
    pub name: String,
    pub created_at: String,
    /// Name of the designated platform, or null.
    pub platform: Option<String>,
}

/// Body of `POST /api/projects`.
#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct CreateProjectBody {
    pub name: String,
}

/// PATCH body: `platform` distinguishes absent (keep) from null (clear)
/// via the `deserialize_some` pattern (already used by this file's
/// update handler — keep that helper).
#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct UpdateProjectBody {
    #[serde(default, deserialize_with = "deserialize_some")]
    pub platform: Option<Option<String>>,
}
```

2. Replace `designation_name` with a platform-name resolver. Move it to
   `api/platforms.rs` as
   `pub(crate) async fn platform_name(state: &AppState, platform_id: Option<i64>) -> Result<Option<String>, ApiError>`
   and import it here (compat needs it too). In `list_projects`, keep the
   list-projection optimization by fetching platforms once and building a
   `HashMap<i64, String>` instead of per-row store calls.

3. `create_project`: drop the flavor branch; the validation message
   becomes `"project body must be { name: string }"`.

4. `update_project`:

```rust
async fn update_project(
    State(state): State<AppState>,
    Path(name): Path<String>,
    Json(value): Json<serde_json::Value>,
) -> Result<Json<ProjectView>, ApiError> {
    let body: UpdateProjectBody = serde_json::from_value(value).map_err(|_| {
        ApiError::validation_error("project update must be { platform?: string | null }")
    })?;

    state.store.get_project(&name).await.map_err(|_| {
        ApiError::with_reason(
            ApiErrorCode::NotFound,
            "unknown_project",
            format!("project `{name}` not found"),
        )
    })?;

    match body.platform {
        None => {}
        Some(Some(platform)) => {
            if state.store.get_platform(&platform).await.is_err() {
                return Err(ApiError::with_reason(
                    ApiErrorCode::NotFound,
                    "unknown_platform",
                    format!("platform `{platform}` not found"),
                ));
            }
            state.store.set_project_platform(&name, Some(&platform)).await?;
        }
        Some(None) => {
            state.store.set_project_platform(&name, None).await?;
        }
    }

    let project = state.store.get_project(&name).await?;
    let platform = crate::api::platforms::platform_name(&state, project.platform_id).await?;
    Ok(Json(to_view(project, platform)))
}
```

   Design decision: designation to a non-existent platform is a
   **404 `unknown_platform`** (design's Error Handling section), replacing
   the old 400 validation style. The self-designation check disappears
   (cross-entity now).

5. `to_view(project, platform)` maps the new struct.

6. Tests: delete the flavor tests
   (`create_project_with_flavor_host_returns_201`,
   `create_project_rejects_an_invalid_flavor_with_400`, the flavor half of
   `patch_updates_flavor_and_designation`, flavor asserts in
   `list_returns_flavor_and_host_project`). Update the rest:
   - `patch_updates_the_platform` (POST project + POST platform, PATCH
     `{"platform": "plat"}` returns 200 with `platform == "plat"`).
   - `patch_null_clears_the_platform` (explicit null clears; absent key
     keeps).
   - `patch_unknown_platform_is_404_with_reason` (PATCH
     `{"platform": "ghost"}` returns 404, `error.reason == "unknown_platform"`).
   - `list_returns_the_platform_name` (designation shows as `"plat"`).
   - Keep create/list/delete tests, dropping flavor fields from fixtures.

**Verify:** `just check` (may still fail on other files — this file must be clean)
**Commit:** `feat(api): project routes lose flavor and gain platform designation`

### Task 4.2: Platform routes (new file, absorbs rescan)
**File:** `app/src/api/platforms.rs` (new)
**Test:** inline tests in the same file
**Depends:** 2.2, 3.1

Full new module:

```rust
// app/src/api/platforms.rs
//
// Platform endpoints: list, create, delete and the platform-scoped
// rescan (moved from api/rescan.rs). Handlers talk to the store through
// the `AppState` seam and render every failure through the shared
// `ApiError` envelope.

use axum::extract::{Path, State};
use axum::http::StatusCode;
use axum::routing::{get, post};
use axum::{Json, Router};
use serde::{Deserialize, Serialize};

use crate::adapters::OpenCodeAdapter;
use crate::store::ops::Platform;

use super::error::{ApiError, ApiErrorCode};
use super::source::resolve_tree_dir;
use super::AppState;

// --- Wire types ---

/// A platform as rendered to API clients.
#[derive(Debug, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct PlatformView {
    pub id: i64,
    pub name: String,
    pub created_at: String,
}

/// Body of `POST /api/platforms`.
#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct CreatePlatformBody {
    pub name: String,
}

/// Longest accepted platform name (characters, after trimming).
const MAX_NAME_LENGTH: usize = 255;

/// Resolve a platform NAME from its row id (for project views and
/// compat). Shared with `api::projects` and `api::compat`.
pub(crate) async fn platform_name(
    state: &AppState,
    platform_id: Option<i64>,
) -> Result<Option<String>, ApiError> {
    let Some(id) = platform_id else {
        return Ok(None);
    };
    let all = state.store.list_platforms().await?;
    Ok(all.iter().find(|platform| platform.id == id).map(|p| p.name.clone()))
}

fn to_view(platform: Platform) -> PlatformView {
    PlatformView {
        id: platform.id,
        name: platform.name,
        created_at: platform.created_at,
    }
}

// --- Handlers ---

/// Create a platform: 201 with the stored row, 409 on a duplicate name,
/// 400 on a blank or over-long name.
async fn create_platform(
    State(state): State<AppState>,
    Json(value): Json<serde_json::Value>,
) -> Result<(StatusCode, Json<PlatformView>), ApiError> {
    let body: CreatePlatformBody = serde_json::from_value(value).map_err(|_| {
        ApiError::validation_error("platform body must be { name: string }")
    })?;
    let name = body.name.trim();
    if name.is_empty() {
        return Err(ApiError::validation_error("platform name must not be blank"));
    }
    if name.chars().count() > MAX_NAME_LENGTH {
        return Err(ApiError::validation_error(format!(
            "platform name must be at most {MAX_NAME_LENGTH} characters"
        )));
    }
    let platform = state.store.create_platform(name).await?;
    Ok((StatusCode::CREATED, Json(to_view(platform))))
}

/// List all platforms, ordered by name (the store guarantees the order).
async fn list_platforms(
    State(state): State<AppState>,
) -> Result<Json<Vec<PlatformView>>, ApiError> {
    let platforms = state.store.list_platforms().await?;
    Ok(Json(platforms.into_iter().map(to_view).collect()))
}

/// Delete a platform and its data: 204 on success, 404 for an unknown
/// name.
async fn delete_platform(
    State(state): State<AppState>,
    Path(name): Path<String>,
) -> Result<StatusCode, ApiError> {
    state.store.delete_platform(&name).await?;
    Ok(StatusCode::NO_CONTENT)
}

// --- Rescan (moved from api/rescan.rs) ---

/// Outcome of one tag's rescan.
#[derive(Debug, Serialize)]
#[serde(rename_all = "snake_case")]
pub enum RescanOutcome {
    Ok,
    MissingTree,
    ScanError,
}

/// Per-tag result row.
#[derive(Debug, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct RescanOutcomeView {
    pub label: String,
    pub outcome: RescanOutcome,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub error: Option<String>,
}

/// Response of `POST /api/platforms/{name}/rescan`.
#[derive(Debug, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct RescanResponse {
    pub results: Vec<RescanOutcomeView>,
}

/// Re-scan every stored version tree of the platform and upsert the
/// platform surfaces found. Unknown platforms are not found; everything
/// else is reported per tag. Fresh platforms (no legacy version rows)
/// report an empty result list.
async fn rescan_platform(
    State(state): State<AppState>,
    Path(name): Path<String>,
) -> Result<Json<RescanResponse>, ApiError> {
    state.store.get_platform(&name).await.map_err(|_| {
        ApiError::with_reason(
            ApiErrorCode::NotFound,
            "unknown_platform",
            format!("platform `{name}` not found"),
        )
    })?;

    let versions = state.store.list_platform_versions(&name).await?;
    let mut results = Vec::new();
    for summary in versions {
        let outcome = match state.store.get_platform_version(&name, &summary.label).await {
            Err(error) => RescanOutcomeView {
                label: summary.label,
                outcome: RescanOutcome::ScanError,
                error: Some(error.to_string()),
            },
            Ok(version) => match resolve_tree_dir(&state, &version.source_tree) {
                Err(error) => RescanOutcomeView {
                    label: summary.label,
                    outcome: RescanOutcome::MissingTree,
                    error: Some(error.message.clone()),
                },
                Ok(tree) if !tree.is_dir() => RescanOutcomeView {
                    label: summary.label,
                    outcome: RescanOutcome::MissingTree,
                    error: None,
                },
                Ok(tree) => match OpenCodeAdapter::scan_host_surface(&tree, &summary.label) {
                    Ok(surface) => {
                        match state.store.upsert_platform_surface(&name, &surface).await {
                            Ok(()) => RescanOutcomeView {
                                label: summary.label,
                                outcome: RescanOutcome::Ok,
                                error: None,
                            },
                            Err(error) => RescanOutcomeView {
                                label: summary.label,
                                outcome: RescanOutcome::ScanError,
                                error: Some(error.to_string()),
                            },
                        }
                    }
                    Err(error) => RescanOutcomeView {
                        label: summary.label,
                        outcome: RescanOutcome::ScanError,
                        error: Some(error.to_string()),
                    },
                },
            },
        };
        results.push(outcome);
    }
    Ok(Json(RescanResponse { results }))
}

// --- Routes ---

/// Platform routes: `GET|POST /api/platforms`, `DELETE
/// /api/platforms/{name}`, `POST /api/platforms/{name}/rescan`.
pub fn routes() -> Router<AppState> {
    Router::new()
        .route("/api/platforms", get(list_platforms).post(create_platform))
        .route("/api/platforms/{name}", axum::routing::delete(delete_platform))
        .route("/api/platforms/{name}/rescan", post(rescan_platform))
}
```

   Executor: copy the exact per-tag outcome logic from
   `app/src/api/rescan.rs` (it is the source of truth for the rescan
   behaviour; the sketch above mirrors it) and the exact `test_app()`
   fixture shape from `api/projects.rs` (MockStore + tower oneshot).

Tests (inline):
- `create_platform_trims_and_returns_201_camel_case` (body has no flavor;
  `id`, `name`, `createdAt`).
- `duplicate_platform_name_is_a_conflict` (409, `error.code == "conflict"`).
- `blank_platform_name_is_a_validation_error` / over-long (400).
- `list_platforms_returns_platforms_ordered_by_name`.
- `delete_platform_returns_204_and_unknown_is_404`.
- `rescan_of_unknown_platform_is_404_with_reason` (`unknown_platform`).
- `rescan_reports_missing_tree_per_tag` (seed a legacy version row under
  the platform via the MockStore version map after creating the platform).
- `rescan_scans_host_trees_and_upserts_surfaces` (port the host-tree
  fixture writer from `api/rescan.rs`; assert
  `store.list_platform_surfaces("hostdemo")` has the tag and tools; a
  second rescan is idempotent).
- `rescan_of_a_fresh_platform_reports_no_results` (no versions: empty
  `results`).

**Verify:** `just check`
**Commit:** `feat(api): add platform routes with platform-scoped rescan`

### Task 4.3: Compat routes
**File:** `app/src/api/compat.rs`
**Test:** inline tests (updated)
**Depends:** 2.2, 3.1, 4.2 (imports `platform_name` from `api::platforms`)

1. Query types:

```rust
/// Query parameters of `GET /api/projects/{name}/compat`.
#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct CompatQuery {
    /// Plugin version label to check.
    pub version: String,
    /// Platform tag whose surface the plugin targets.
    pub tag: String,
    /// Optional adjacent older platform tag for rename derivation.
    pub older_tag: Option<String>,
    /// Explicit platform whose surfaces are checked; overrides the
    /// project's designation.
    pub platform: Option<String>,
}

/// Query parameters of `GET /api/projects/{name}/compat/platform`.
#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct CompatPlatformQuery {
    pub version: String,
}

/// Platform-surface metadata for the compat panel: the designated
/// platform (null when none), its tags semver-first, and the suggested
/// tag to check against.
#[derive(Debug, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct CompatPlatformView {
    pub sdk_range: Option<String>,
    pub platform: Option<String>,
    pub tags: Vec<String>,
    pub suggested_tag: Option<String>,
}
```

2. Replace `resolve_surface_project` with:

```rust
/// Resolve the platform NAME whose surfaces a check uses, in the
/// design's order: explicit `platform` param, then the project's
/// designated platform. The legacy same-project fallback is removed.
async fn resolve_surface_platform(
    state: &AppState,
    project: &crate::store::ops::Project,
    explicit: Option<&str>,
) -> Result<String, ApiError> {
    if let Some(platform_name) = explicit {
        state.store.get_platform(platform_name).await.map_err(|_| {
            ApiError::with_reason(
                ApiErrorCode::NotFound,
                "unknown_platform",
                format!("platform `{platform_name}` not found"),
            )
        })?;
        return Ok(platform_name.to_string());
    }
    if let Some(platform_id) = project.platform_id {
        let all = state.store.list_platforms().await?;
        if let Some(platform) = all.iter().find(|candidate| candidate.id == platform_id) {
            return Ok(platform.name.clone());
        }
    }
    Err(ApiError::with_reason(
        ApiErrorCode::NotFound,
        "no_platform",
        format!("project `{}` has no designated platform", project.name),
    ))
}
```

3. `get_compat`: use `resolve_surface_platform`; surfaces come from
   `state.store.list_platform_surfaces(&surface_platform)`; the
   `no_host_project` reason is replaced by `no_platform` (produced by the
   resolver). `plugin_sdk_range` unchanged.

4. Rename `get_compat_hosts` to `get_compat_platform`; route
   `/api/projects/{name}/compat/platform`; unknown project returns 404
   `unknown_project`; unknown version returns 404 `unknown_version`;
   platform name via
   `crate::api::platforms::platform_name(&state, project.platform_id)`;
   tags from `list_platform_surfaces(platform)` when `Some`, else empty;
   response `CompatPlatformView`.

5. Routes:

```rust
pub fn routes() -> Router<AppState> {
    Router::new()
        .route("/api/projects/{name}/compat", get(get_compat))
        .route("/api/projects/{name}/compat/platform", get(get_compat_platform))
}
```

6. Tests: rename `hostProject` to `platform` in URLs and asserts;
   `body["hostProject"]` becomes `body["platform"]`; route `/compat/hosts`
   becomes `/compat/platform`; DELETE the same-project fallback behaviour
   (no test asserts it); ADD:

```rust
    #[tokio::test]
    async fn compat_without_designation_or_param_is_404_no_platform() {
        let (app, store, _trees) = test_app();
        seed_version(&store, "v2.6.7", "read").await;
        upsert_surface(&store, "demo", "v2.6.7", &["read"]).await; // surfaces exist but undesignated

        let response = app
            .oneshot(get_json("/api/projects/demo/compat?version=v2.6.7&tag=v2.6.7"))
            .await
            .expect("response");
        assert_eq!(response.status(), StatusCode::NOT_FOUND);
        let body = body_json(response).await;
        assert_eq!(body["error"]["reason"], "no_platform");
    }
```

   (The `upsert_surface` helper now calls
   `store.upsert_platform_surface`.) Keep the rename-derivation, ordering
   and unknown-param tests with the new names.

**Verify:** `just check`
**Commit:** `feat(api): compat speaks platform terms and drops the same-project fallback`

### Task 4.4: Import routes under both roots
**File:** `app/src/api/jobs.rs`
**Test:** inline tests (updated)
**Depends:** 2.2, 3.1, 4.5 (uses `ImportEntity` from `importer::jobs`)

1. Add routes (keep `/api/jobs/*` and `/api/git-refs` untouched):

```rust
    let routes = routes
        .route("/api/projects/{name}/imports/archive", post(import_archive))
        .route("/api/projects/{name}/imports/git", post(import_git))
        .route("/api/platforms/{name}/imports/archive", post(import_platform_archive))
        .route("/api/platforms/{name}/imports/git", post(import_platform_git));
```

2. The existing `import_archive`/`import_git` handlers gain an entity
   parameter. Concretely: extract the shared bodies into
   `import_archive_for(entity: ImportEntity, ...)` /
   `import_git_for(entity: ImportEntity, ...)`; the four route handlers
   are thin wrappers passing `ImportEntity::Project` or
   `ImportEntity::Platform`. Everything else (multipart parsing, 202 +
   `ImportResponse`, label fallback, unknown-entity pre-check) is
   unchanged — but the unknown-name pre-check must consult the right
   table: project routes check `store.get_project`, platform routes check
   `store.get_platform` (404 body unchanged: `error.code == "not_found"`;
   add `reason` `unknown_project` / `unknown_platform` respectively —
   match the current handler's reason shape if it emits one).

3. Pass `entity` into `jobs.start_archive(..., entity)` /
   `jobs.start_git(..., entity)` (signature changed in Task 4.5).

4. Tests: duplicate the archive/git happy-path tests for the platform
   routes (`platform_archive_import_returns_202_and_stores_the_surface` —
   assert via `store.list_platform_surfaces` that a surface row exists and
   NO version row was stored; use the host-tree fixture from
   `importer/jobs.rs` tests). Add
   `platform_import_of_unknown_platform_fails_the_job` and
   `project_import_of_a_platform_name_fails_the_job` (a platform name
   under a project route must not import — the job fails with the
   unknown-project reason).

**Verify:** `just check`
**Commit:** `feat(api): import routes exist under both entity roots`

### Task 4.5: Importer dispatch
**File:** `app/src/importer/jobs.rs`
**Test:** inline tests (updated)
**Depends:** 2.2, 3.1

1. Define and re-export:

```rust
/// Which entity an import job targets; chosen by the API route, not by
/// a stored flavor.
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub enum ImportEntity {
    Project,
    Platform,
}
```

2. `JobManager::start_archive` / `start_git` gain an
   `entity: ImportEntity` parameter, stored on `JobRunner`.

3. Replace `detect_scan_store` (flavor read) with a direct dispatch:

```rust
    /// Shared pipeline tail: dispatch on the entity kind carried by the
    /// route that started the job.
    async fn dispatch_scan_store(
        self,
        entity: ImportEntity,
        project: String,
        label: String,
        source: String,
        tree_dir: PathBuf,
    ) {
        match entity {
            ImportEntity::Project => {
                self.plugin_scan_store(project, label, source, tree_dir).await
            }
            ImportEntity::Platform => {
                self.platform_scan_store(project, label, tree_dir).await
            }
        }
    }
```

   `run_archive`/`run_git` call
   `self.dispatch_scan_store(self.entity, ...)`. The `get_project`
   existence check moves into `plugin_scan_store` (project jobs) — keep
   the `StoreError::NotFound` to `"project `{project}` does not exist"`
   failure message there; platform jobs check `get_platform` with
   `"platform `{project}` does not exist"`.

4. Rename `host_scan_store` to `platform_scan_store`; body identical
   except `self.store.upsert_platform_surface(&project, &surface)` and the
   failure message `"storing the platform surface failed: {error}"`.
   Delete the local `Flavor` enum (grep `enum Flavor` to confirm it is
   file-local; if shared, delete it here and fix importers).

5. Rename host to platform in comments and test names:
   `host_flavor_import_stores_host_surface` becomes
   `platform_import_stores_platform_surface` (create the platform with
   `create_platform`, start the job with `ImportEntity::Platform`, assert
   `list_platform_surfaces`);
   `plugin_flavor_is_the_default_for_new_projects` is deleted (no flavor
   exists); the `host_zip()` fixture helper keeps its name or becomes
   `platform_zip()` (executor's choice, mechanical).

6. Analyzer-crate rename: if `crates/analyzer` exposes
   `scan_host_surface`/`HostSurfaceData` and the rename is mechanical
   (grep `crates/` for `host` — struct + fn + call sites in
   `api/compat.rs`, `api/platforms.rs`, `importer/jobs.rs`), rename to
   `scan_platform_surface`/`PlatformSurfaceData` in the analyzer crate
   and update the three app-crate call sites; otherwise keep analyzer
   names and note it in the final report.

**Verify:** `just check`
**Commit:** `feat(importer): dispatch import pipelines by route entity kind`

### Task 4.6: Module registry
**File:** `app/src/api/mod.rs`
**Test:** none
**Depends:** 4.2

- Add `pub mod platforms;`
- Remove `pub mod rescan;`
- Keep everything else.

**Verify:** `just check`
**Commit:** `chore(api): register the platforms module, drop rescan`

### Task 4.7: Router + old file removal
**Files:** `app/src/routes.rs` (modify) and **delete** `app/src/api/rescan.rs`
**Test:** none
**Depends:** 4.1, 4.2, 4.3, 4.4, 4.6

- In `routes.rs`: replace `api::rescan` in the router merge list with
  `api::platforms` (final list: `api::{projects, platforms, versions,
  diff, file_diff, compat, source, jobs, kinds, display_settings,
  view_state, colour_settings}` — match the real merge list in the file).
- Delete `app/src/api/rescan.rs` (its content moved into
  `api/platforms.rs` in Task 4.2).

**Verify:** `just check`
**Commit:** `feat(api): mount platform routes and remove the project rescan route`

---

## Batch 5: Backend Gate (1 implementer)

### Task 5.1: Backend green
**Files:** none new (fix-ups across `app/src` as needed)
**Depends:** Batch 4

```bash
cd /home/archuser/projects/home-repo/collection/project-stack-collection/stacks/tools/harness-atlas
just check    # iterate until clean
just test     # full cargo test gate — must pass
```

Fix any remaining compile errors or test failures from Batches 2-4.
Grep the whole `app/src` for leftovers:

```bash
grep -rn "flavor\|host_project\|hostProject\|host_surfaces\|HostSurface\|no_host_project" app/src --include="*.rs"
```

Expected remaining hits: NONE (analyzer-crate names only if Task 4.5 kept
them; report them if so).

**Verify:** `just test` passes.
**Commit:** `test(backend): entity separation green`

---

## Batch 6: Frontend Foundation (parallel — 2 implementers)

### Task 6.1: Types
**File:** `app/ui/src/shared/types/atlas.ts`
**Test:** none (types are exercised by the component suites)
**Depends:** none (contract fixed by the design)

1. Delete `export type ProjectFlavor = 'plugin' | 'host';`

2. Replace the project view:

```typescript
/** A plugin project as rendered by the API. */
export interface ProjectView {
  id: number;
  name: string;
  createdAt: string;
  /** Name of the designated platform, or null. */
  platform: string | null;
}

/** A platform as rendered by the API. */
export interface PlatformView {
  id: number;
  name: string;
  createdAt: string;
}
```

3. Rename the compat hosts view (around line 402):

```typescript
/** Metadata for the compat panel, from
    `GET /api/projects/{name}/compat/platform`. */
export interface CompatPlatformView {
  sdkRange: string | null;
  platform: string | null;
  tags: string[];
  suggestedTag: string | null;
}
```

   (Delete `CompatHostsView`.) `RescanOutcomeView`/`RescanResponse` keep
   their shapes; update their doc comments to
   `POST /api/platforms/{name}/rescan`.

**Verify:** `bunx tsc --noEmit` from `app/ui` (expect errors in consumers
until Batch 7/8 — this file itself must be clean).
**Commit:** `feat(ui): split project and platform view models`

### Task 6.2: API client
**File:** `app/ui/src/shared/services/atlas-api.ts`
**Test:** none (mocked in component suites)
**Depends:** 6.1

Reorganize into per-entity sections; exact functions:

```typescript
// --- Projects (plugin entity) ---

/** Create a project. */
export async function createProject(name: string): Promise<ProjectView> {
  return request('/api/projects', {
    method: 'POST',
    body: JSON.stringify({ name }),
  });
}

/** Update a project's platform designation. `platform: null` clears it;
    an absent key keeps it. */
export async function updateProject(
  project: string,
  changes: { platform?: string | null },
): Promise<ProjectView> {
  return request(`/api/projects/${encodeURIComponent(project)}`, {
    method: 'PATCH',
    body: JSON.stringify(changes),
  });
}

export async function listProjects(): Promise<ProjectView[]> { /* GET /api/projects, unchanged shape */ }
export async function deleteProject(project: string): Promise<void> { /* unchanged */ }

// --- Platforms (platform entity) ---

export async function listPlatforms(): Promise<PlatformView[]> {
  return request('/api/platforms');
}

export async function createPlatform(name: string): Promise<PlatformView> {
  return request('/api/platforms', {
    method: 'POST',
    body: JSON.stringify({ name }),
  });
}

export async function deletePlatform(platform: string): Promise<void> {
  return request(`/api/platforms/${encodeURIComponent(platform)}`, {
    method: 'DELETE',
  });
}

/** Re-scan every stored tree of a platform and upsert its surfaces. */
export async function rescanPlatform(platform: string): Promise<RescanResponse> {
  return request(
    `/api/platforms/${encodeURIComponent(platform)}/rescan`,
    { method: 'POST' },
  );
}
```

Compat functions:

```typescript
/** Check a project version against a platform surface. `platform`
    overrides the project's designation. */
export async function getCompat(
  project: string,
  version: string,
  tag: string,
  olderTag?: string,
  platform?: string,
): Promise<CompatReport> {
  const params = new URLSearchParams({ version, tag });
  if (olderTag !== undefined) params.set('olderTag', olderTag);
  if (platform !== undefined) params.set('platform', platform);
  return request(
    `/api/projects/${encodeURIComponent(project)}/compat?${params}`,
  );
}

/** Platform metadata for the compat panel (designated platform + tags). */
export async function getCompatPlatform(
  project: string,
  version: string,
): Promise<CompatPlatformView> {
  return request(
    `/api/projects/${encodeURIComponent(project)}/compat/platform?version=${
      encodeURIComponent(version)
    }`,
  );
}
```

Delete `rescanProject` (the project rescan route is gone) and
`getCompatHosts`. Keep jobs, kinds, settings, versions, diff, source
functions unchanged. Update the import list from
`@/shared/types/atlas` accordingly. Executor: match the existing
`request` helper's exact idiom (error handling, JSON parsing) — the
bodies above show the contract, the plumbing must copy the file's
current style.

**Verify:** `bunx tsc --noEmit` from `app/ui` (consumers may still error).
**Commit:** `feat(ui): per-entity API client functions`

---

## Batch 7: Frontend Components (parallel — 8 implementers)

All depend on Batch 6. Update each file's co-located `*.test.ts` in the
same task (one test file per implementation file, same task).

### Task 7.1: Projects controller
**File:** `app/ui/src/pages/projects.controller.ts` (+ `projects.controller.test.ts`)
**Depends:** 6.1, 6.2

- `ProjectsController` keeps: `projects` collection, `load()`
  (`listProjects`), `createProject(name)` (no flavor param),
  `deleteProject`, `updateProject(name, { platform })`.
- Delete the flavor getters `pluginProjects`/`hostProjects` and the
  `flavor` field of `CreateOptions`.
- Keep the event/callback wiring shape (`onChange` etc.) unchanged.
- Tests: drop the flavor-partition describe block (`ProjectsController
  flavor getters`); the `updateProject` test becomes
  `controller.updateProject('micode', { platform: 'plat' })`; the
  `startImport` flavor test becomes an entity test (see 7.5); the fixture
  `project()` returns `{ id, name, createdAt, platform: null }`.

**Verify:** `bun test src/pages/projects.controller.test.ts` from `app/ui`
**Commit:** `feat(ui): projects controller loses flavor getters`

### Task 7.2: Platforms controller (new)
**File:** `app/ui/src/pages/platforms.controller.ts` (+ `platforms.controller.test.ts`)
**Depends:** 6.1, 6.2

New file mirroring `projects.controller.ts`'s structure:

```typescript
// app/ui/src/pages/platforms.controller.ts
//
// Collection controller for the platform entity: loads, creates and
// deletes platforms through the API client and notifies subscribers.

import {
  createPlatform,
  deletePlatform,
  listPlatforms,
  rescanPlatform,
} from '@/shared/services/atlas-api';
import type { PlatformView } from '@/shared/types/atlas';

/** Callbacks the page wires to react to controller changes. */
export interface PlatformsControllerDeps {
  onChange: () => void;
}

export class PlatformsController {
  platforms: PlatformView[] = [];

  private readonly deps: PlatformsControllerDeps;

  constructor(deps: PlatformsControllerDeps) {
    this.deps = deps;
  }

  /** Load all platforms from the API. */
  async load(): Promise<void> {
    this.platforms = await listPlatforms();
    this.deps.onChange();
  }

  /** Create a platform and refresh the collection. */
  async createPlatform(name: string): Promise<PlatformView> {
    const platform = await createPlatform(name);
    await this.load();
    return platform;
  }

  /** Delete a platform and refresh the collection. */
  async deletePlatform(name: string): Promise<void> {
    await deletePlatform(name);
    await this.load();
  }

  /** Re-scan a platform's stored trees and refresh. */
  async rescan(name: string): Promise<void> {
    await rescanPlatform(name);
    this.deps.onChange();
  }
}
```

   (Executor: match the exact reactive/notification idiom
   `projects.controller.ts` uses — if it uses a different base class or
   event emitter, mirror it; the body above is the behavioural contract.)

Tests: `load populates platforms`, `createPlatform calls the API and
refreshes`, `deletePlatform refreshes`, `rescan calls rescanPlatform` —
mock `atlas-api` the same way `projects.controller.test.ts` does.

**Verify:** `bun test src/pages/platforms.controller.test.ts` from `app/ui`
**Commit:** `feat(ui): add platforms controller`

### Task 7.3: Layout
**File:** `app/ui/src/pages/projects/projects-layout.ts` (+ test)
**Depends:** 6.1

- Props: `@property({ type: Array }) projects: ProjectView[] = [];` and
  `@property({ type: Array }) platforms: PlatformView[] = [];` (replace
  `pluginProjects`/`hostProjects`).
- The `add-project` event detail becomes
  `{ entity: 'project' | 'platform' }` (no flavor); the Projects section
  dispatches `'project'`, the Platforms section `'platform'`.
- Section rendering unchanged otherwise (labels stay "Projects" /
  "Platforms").
- Tests: rename props; the emitted detail asserts `entity` values
  (`['platform']`, `['project']`, `['project', 'platform']` in the
  existing three tests).

**Verify:** `bun test src/pages/projects/projects-layout.test.ts` from `app/ui`
**Commit:** `feat(ui): layout takes projects and platforms props`

### Task 7.4: Grid + sidebar
**Files:** `app/ui/src/pages/projects/projects-grid.ts` (+ test) and `app/ui/src/pages/projects/projects-sidebar.ts` (+ test if present — glob `projects-sidebar*`)
**Depends:** 6.1

Grid:
- Prop `projects: ProjectView[]` (already-filtered list; the `mode`
  flavor-label comment is reworded).
- `_flavorLabel` becomes `_platformLabel(project)`: returns
  `msg(msgStr`Platform: ${project.platform}`)` when
  `project.platform !== null`, else the existing muted default line
  (reworded to platform terms, still no "Plugin" word).
- `card-settings` event detail: `{ project: ProjectView; entity:
  'project' | 'platform' }` (drop `flavor`; the page routes by which
  section rendered the card — pass `entity` in the detail so the page can
  open the right modal).
- Tests: fixtures without flavor; detail asserts `entity`.

Sidebar: replace `pluginProjects`/`hostProjects` props with
`projects`/`platforms`; counts/labels unchanged. Update its test the same
way (if a test file exists).

**Verify:** `bun test src/pages/projects/` from `app/ui`
**Commit:** `feat(ui): grid and sidebar speak platform terms`

### Task 7.5: Import dialog
**File:** `app/ui/src/features/import/import-dialog.ts` (+ test)
**Depends:** 6.1, 6.2

- Replace `@property({ type: String }) fixedFlavor: ProjectFlavor | null`
  with `@property({ type: String }) entity: 'project' | 'platform' | null`
  (null = creation flow with the entity select visible).
- Replace the internal `@state() private flavor` with
  `@state() private entityKind: 'project' | 'platform' = 'project'`;
  `reset()` sets `this.entityKind = this.entity ?? 'project'`.
- Creation calls: `createProject(name)` for the project entity;
  `createPlatform(name)` for the platform entity (import the platform
  function). The payloads at lines ~394/408 drop `flavor`.
- The entity select options (NO "Plugin" word):

```typescript
options = [
  { value: 'project', label: msg('Project (scan versions)') },
  { value: 'platform', label: msg('Platform (store platform surfaces)') },
];
```

- Heading: "Add project" for the project entity, "Add platform" for the
  platform entity (replaces the flavor-based heading logic at ~line 442).
- The `fixedFlavor === null` render branch becomes `entity === null`.
- Tests: the flavor-select test becomes an entity-select test (options
  `['project', 'platform']`; picking platform flows into
  `createPlatform`); the `fixedFlavor` describe block becomes
  `import-dialog entity` (`entity='project'` hides the select and shows
  the project heading; `entity='platform'` locks across close/reopen;
  without `entity` both options render). Fixture mocks: `createProject`
  records no flavor; add a `createPlatform` mock.

**Verify:** `bun test src/features/import/` from `app/ui`
**Commit:** `feat(ui): import dialog takes an entity prop`

### Task 7.6: Compat panel
**File:** `app/ui/src/features/versions/components/compat-panel.ts` (+ test)
**Depends:** 6.1, 6.2

- `getCompatHosts(...)` becomes `getCompatPlatform(...)`; `this.hosts`
  may keep its variable name (executor's choice) but its TYPE becomes
  `CompatPlatformView`.
- `hosts.hostProject` reads become `platformInfo.platform`.
- The reason switch case `'no_host_project':` becomes `'no_platform':`
  (same quiet-hint branch).
- Comments reworded host to platform.
- Tests: rename the mocked endpoint/fields; add/keep a test asserting the
  `no_platform` reason renders the quiet hint.

**Verify:** `bun test src/features/versions/` from `app/ui`
**Commit:** `feat(ui): compat panel reads the platform compat endpoint`

### Task 7.7: Localization
**File:** `app/ui/xliff/ru.xlf` (+ any message source files under `app/ui` that carry the English sources — glob `app/ui/xliff/*` and grep `app/ui/src` for `msg(` sources)
**Depends:** 6.1

- Update targets for renamed strings introduced by Tasks 7.3-7.6
  ("Platform: ${platform}" stays; new entity-select labels and headings
  get Russian targets: «Проект (сканировать версии)» /
  «Платформа (сохранять поверхности платформы)», «Добавить платформу»).
- Fix the mistranslation: the rescan label source "Rescan versions" must
  have target «Пересканировать версии» (currently «Проверить версии»).
- Keep all user-visible labels free of the word "Plugin"/«Плагин».

**Verify:** `bun test app-component.locale.test.ts` from `app/ui` (or the
repo's locale test entry) plus a grep that no `Плагин` appears in
user-visible strings.
**Commit:** `fix(ui): localize renamed platform strings and correct rescan label`

### Task 7.8: App shell wiring
**File:** `app/ui/src/app-component.ts` (+ `app-component.test.ts`) — ONLY if it references `ProjectFlavor`, `hostProjects`, `fixedFlavor` or the compat/rescan API (grep first)
**Depends:** 6.1, 6.2

Mechanical rename following Tasks 7.1-7.6 vocabulary. If grep shows no
hits, mark this task no-op in the report.

**Verify:** `bunx tsc --noEmit` from `app/ui` must be clean after Batch 7.
**Commit:** `refactor(ui): app shell follows the entity split`

---

## Batch 8: Page Composition (1 implementer)

### Task 8.1: Projects page
**File:** `app/ui/src/pages/projects-page.ts` (+ `projects-page.test.ts`)
**Depends:** 7.1, 7.2, 7.3, 7.4, 7.5

1. Instantiate both controllers:

```typescript
private projectsController = new ProjectsController({ onChange: () => this.requestUpdate() });
private platformsController = new PlatformsController({ onChange: () => this.requestUpdate() });
```

   (Match the existing controller instantiation idiom;
   `connectedCallback` loads both.)

2. Layout wiring:

```typescript
<projects-layout
  .projects=${this.projectsController.projects}
  .platforms=${this.platformsController.platforms}
  @add-project=${(e: CustomEvent<{ entity: 'project' | 'platform' }>) =>
    this.openImportModal(e.detail.entity)}
  @card-settings=${(e: CustomEvent<{ project: ProjectView; entity: 'project' | 'platform' }>) =>
    this.openSettingsModal(e.detail.project, e.detail.entity)}
>
```

3. State: `@state() private importEntity: 'project' | 'platform' | null =
   null;` and `@state() private settingsEntity: 'project' | 'platform' =
   'project';` (replace `importFlavor`/`settingsFlavor`).

4. `openSettingsModal(project, entity)`: `this.draftPlatform =
   project.platform;` (replace `draftHostProject`).

5. The settings submit calls `updateProject(name, { platform:
   this.draftPlatform })` — absent vs null semantics preserved (absent
   key when untouched, explicit null when "None" picked).

6. The platform picker options are built from
   `this.platformsController.platforms` ONLY (filtering out the project's
   own name is no longer needed — platforms are a different entity); the
   "None (same project)" option becomes label `msg('None')` with value
   `null`.

7. The platform-settings modal (the one previously gated on
   `settingsFlavor === 'host'`) calls
   `this.platformsController.rescan(name)`; the project-settings modal
   keeps designation editing only.

8. Import dialog wiring: `.entity=${this.importEntity}` (replaces
   `.fixedFlavor`).

9. Tests: picker options come from platforms only (a project named like a
   platform must NOT appear); "None" clears; the platform modal triggers
   rescan; the import modal receives the entity.

**Verify:** `bun test src/pages/projects-page.test.ts` from `app/ui`
**Commit:** `feat(ui): projects page composes both entity controllers`

---

## Batch 9: Gates (parallel — 2 implementers)

### Task 9.1: Frontend green
**Depends:** Batch 8

```bash
cd /home/archuser/projects/home-repo/collection/project-stack-collection/stacks/tools/harness-atlas/app/ui
bun test
```

Update any remaining failing suites (the ~665 existing tests) to the new
model. Grep leftovers:

```bash
grep -rn "ProjectFlavor\|fixedFlavor\|hostProject\|pluginProjects\|hostProjects\|compat/hosts\|rescanProject" app/ui/src
```

Expected: NONE.

**Verify:** `bun test` passes.
**Commit:** `test(ui): entity separation green`

### Task 9.2: Full gate
**Depends:** 9.1

```bash
cd /home/archuser/projects/home-repo/collection/project-stack-collection/stacks/tools/harness-atlas
just test
```

**Verify:** passes. Report done; NO git commands.

---

## Executor Ground Rules

- **NO git commands.** The user commits manually; `Commit:` lines are
  message suggestions only.
- All file contents in English; UI labels never contain the word
  "Plugin"/«Плагин»; section labels stay "Projects"/"Platforms".
- Touch nothing outside the harness-atlas repo.
- TDD: for each task with tests, write/update the test first, watch it
  fail (or compile-fail), implement, watch it pass.
- Backend iteration: `just check`; gates: `just test` (backend),
  `bun test` from `app/ui` (frontend).
- If a mechanical rename in `crates/analyzer` turns out non-trivial,
  keep analyzer names, finish the app-crate rename, and report the
  deferred analyzer rename explicitly.
