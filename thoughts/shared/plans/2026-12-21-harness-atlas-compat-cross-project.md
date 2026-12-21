# Harness-Atlas Cross-Project Compat Implementation Plan

**Goal:** Make project flavor a first-class `projects` column, let plugin projects designate a host project whose host surfaces the compat check uses, and give the UI the endpoints it needs (hosts metadata, PATCH settings, rescan).

**Architecture:** Forward-only SQLite migration `0011` adds `projects.flavor` + `projects.host_project_id` (FK, ON DELETE SET NULL) and backfills flavor from the legacy view-state key. The `StoreOps` trait gains three small ops (create-with-flavor, set-flavor, set-designation) implemented in SQLite and MockStore. The API gains `PATCH /api/projects/{name}`, `GET /api/projects/{name}/compat/hosts`, `POST /api/projects/{name}/rescan`, an optional `hostProject` compat param, and structured 404 `reason` codes in the shared error envelope. The importer reads flavor from the column instead of the view-state document. The UI compat panel fetches host tags itself and renders a host-tag select; the projects page gets a per-card settings dialog.

**Design:** `thoughts/shared/designs/2026-12-21-harness-atlas-compat-cross-project-design.md`

**Repo:** all work happens in `/home/archuser/projects/home-repo/collection/project-stack-collection/stacks/tools/harness-atlas` (Cargo workspace root = repo root; `crates/analyzer` is NOT touched). Cargo commands run from the repo root. UI commands run from `app/ui`.

---

## Verified anchors (re-checked against the repo; design corrections applied)

| Anchor | Verified | Note |
| --- | --- | --- |
| `app/src/store/sqlite.rs:22` | `pub const LATEST_SCHEMA_VERSION: i64 = 10;` | becomes 11 |
| `app/src/store/sqlite.rs:61` | `sqlx::migrate!("src/store/migrations")` | dropping `0011_*.sql` into the dir is enough |
| `app/src/store/sqlite.rs:195-254` | `create_project` (tx: insert project + seed display/colour settings) | flavor variant replicates seeding |
| `app/src/store/sqlite.rs:256-270` | `list_projects` / `get_project` SELECT `id, name, created_at` | add `flavor, host_project_id` |
| `app/src/store/sqlite.rs:858-862` | downgrade test asserts `latest: 10` | becomes 11 |
| `app/src/store/sqlite.rs:1018-1032` | `open_stamps_version_10_...` asserts `user_version == 10` | becomes 11 |
| `app/src/store/ops.rs:34-39` | `Project { id, name, created_at }` | gains `flavor`, `host_project_id` |
| `app/src/store/ops.rs:105` | `pub(crate) fn semver_sort_key` | reusable for tag sorting |
| `app/src/store/ops.rs:173-215` | `upsert_host_surface` / `list_host_surfaces` free fns | key by project NAME (TEXT) |
| `app/src/store/ops.rs:367+` | `#[cfg(test)] mod test_support` (MockStore, `Project` literal ~line 445) | update for new fields/methods |
| `app/src/api/compat.rs:24-33` | `CompatQuery { version, tag, older_tag }` | gains `host_project` |
| `app/src/api/compat.rs:49-76` | `surface_of` closure | resolution order wrapper |
| `app/src/api/compat.rs:95-99` | `plugin_sdk_range` | reused by hosts endpoint |
| `app/src/api/compat.rs:106` | route `/api/projects/{name}/compat` | hosts route added next to it |
| `app/src/api/projects.rs:23-27` | `ProjectView` | gains `flavor`, `hostProject` |
| `app/src/api/projects.rs:46` | `MAX_NAME_LENGTH: usize = 255` | unchanged |
| `app/src/api/projects.rs:91-95` | routes `POST/GET /api/projects`, `DELETE /api/projects/{name}` | add PATCH |
| `app/src/api/error.rs:86-95` | `ErrorBody { error: ErrorDetail { code, message } }` | gains optional `reason` |
| `app/src/api/mod.rs:10-21` | module list | add `pub mod rescan;` |
| `app/src/routes.rs:36-51` | `build()` merges domain routers | merge `rescan::routes()` |
| `app/src/importer/jobs.rs:278-306` | `detect_scan_store` reads view-state `flavor` (297-300) | switches to `projects.flavor` column |
| `app/src/importer/jobs.rs:347-362` | `host_scan_store` → `OpenCodeAdapter::scan_host_surface(&tree_dir, &label)` + `upsert_host_surface(&project, &surface)` | reused by rescan |
| `app/src/importer/jobs.rs:506-520` | `host_zip()` fixture: `opencode/packages/core/src/tool/plugin/read.ts` with `export const name = "read";` | host-tree shape for rescan `ok` test |
| `app/src/importer/jobs.rs:653-674` | `host_flavor_import_stores_host_surface` seeds flavor via view-state | switches to `create_project_with_flavor` |
| `app/ui/src/shared/types/atlas.ts:8-12` | `ProjectView { id, name, createdAt }` | gains `flavor`, `hostProject` |
| `app/ui/src/shared/services/http-client.ts:21-30` | `ApiError { code, status }` | gains `reason` |
| `app/ui/src/shared/services/atlas-api.ts:131-144` | `getCompat(project, version, tag, olderTag?)` | gains `hostProject?`; new wrappers |
| `app/ui/src/features/versions/components/compat-panel.ts:63-94` | props `project, version, tag, olderTag` | tag/olderTag become internal state |
| `app/ui/src/pages/atlas-page.ts:103-119` | `renderCompatPanel` passes `.tag=${compareB}` `.olderTag=${compareA}` | stops passing both |
| `app/ui/src/pages/projects-page.ts:307-348` | project cards | settings dialog entry point |
| `app/ui/src/pages/projects.controller.ts:187-213,347-351` | `init`, `create`, `startImport` | flavor + `updateProject` dep |
| `app/ui/src/features/import/import-dialog.ts:341-400` | `submit()` → `startImport({ isNewProject, ... })` | flavor choice on creation |

**Key asymmetry (design-confirmed):** `host_surfaces.project_id` is TEXT and stores the project **NAME**; the new `projects.host_project_id` is an INTEGER FK to `projects(id)`. Resolution id→name happens in the API layer via `list_projects()` (no new store op needed).

**Confirmed:** `app/Cargo.toml` has no semver crate → `suggestedTag` falls back to the highest tag (sorted by `semver_sort_key` desc). No new dependencies anywhere.

---

## Dependency Graph

```
Batch 1 (parallel):  1.1 migration SQL, 1.2 ops.rs trait+MockStore   [foundation]
Batch 2:             2.1 sqlite.rs impl                              [depends 1.1, 1.2]
Batch 3 (parallel):  3.1 error.rs, 3.2 projects.rs, 3.3 compat.rs,
                     3.4 rescan.rs                                   [3.1: depends none;
                      3.2/3.3/3.4: depend 2.1 (+3.1 for reason codes)]
Batch 4:             3.5 api/mod.rs + routes.rs wiring               [depends 3.4]
Batch 5:             4.1 importer/jobs.rs                            [depends 2.1]
Batch 6 (parallel):  5.1 types/atlas.ts, 5.2 http-client.ts          [foundation UI]
Batch 7:             6.1 atlas-api.ts                                [depends 5.1, 5.2]
Batch 8 (parallel):  6.2 compat-panel.ts, 6.4 projects.controller.ts [depend 6.1]
Batch 9 (parallel):  6.3 atlas-page.ts (dep 6.2), 6.5 projects-page.ts
                     + 6.6 import-dialog.ts (dep 6.4)
Batch 10:            7.1 full verification                           [depends all]
```

17 micro-tasks, 10 batches.

---

## Batch 1: Foundation (parallel — 2 implementers)

### Task 1.1: Migration 0011 — flavor column + host designation
**File:** `app/src/store/migrations/0011_project_flavor_host.sql` (new)
**Test:** none (covered by Task 2.1's migration tests)
**Depends:** none

Create the file with exactly this content:

```sql
-- 0011_project_flavor_host.sql
--
-- Flavor becomes a first-class project column and projects gain a
-- cross-project host designation:
--
--   flavor            'plugin' (default) or 'host'; backfilled from the
--                     legacy view-state key {"flavor": "host"}.
--   host_project_id   the designated host project whose host surfaces a
--                     plugin project checks against (NULL = legacy
--                     same-project behaviour). ON DELETE SET NULL:
--                     deleting the host project clears designations
--                     instead of failing the delete.
--
-- Forward-only: no down migration.

ALTER TABLE projects
    ADD COLUMN flavor TEXT NOT NULL DEFAULT 'plugin'
    CHECK (flavor IN ('plugin', 'host'));

ALTER TABLE projects
    ADD COLUMN host_project_id INTEGER REFERENCES projects(id) ON DELETE SET NULL;

-- Backfill: projects whose view-state document carried the legacy
-- {"flavor": "host"} marker become host projects. The view-state key
-- itself stays (dead data) — no destructive cleanup.
UPDATE projects
   SET flavor = 'host'
 WHERE EXISTS (
    SELECT 1
      FROM project_view_state pvs
     WHERE pvs.project_id = projects.id
       AND json_extract(pvs.data, '$.flavor') = 'host'
);
```

Notes:
- `sqlx::migrate!("src/store/migrations")` (sqlite.rs:61) picks the file up automatically; append-only migrations keep the checksum table happy.
- SQLite allows `ADD COLUMN ... REFERENCES` only with a NULL default — satisfied here.
- Do NOT bump `LATEST_SCHEMA_VERSION` in this task (Task 2.1 does); the current tests stay green because `PRAGMA user_version` is stamped from the constant, independent of the sqlx migration count.

**Verify:** `cargo test -p app store::sqlite` (all green; no behavior change yet)
**Commit:** `feat(store): add project flavor and host designation migration`

### Task 1.2: StoreOps trait — ProjectFlavor, Project fields, three new ops, MockStore
**File:** `app/src/store/ops.rs`
**Test:** same file (`mod tests` + `mod test_support`)
**Depends:** none

1. Add the flavor enum right before the `Project` struct (line ~34):

```rust
/// Which pipeline a project uses and how compat resolves its host
/// surface. `plugin` projects scan plugin snapshots into version rows;
/// `host` projects extract the host surface of an OpenCode host
/// checkout into `host_surfaces`.
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum ProjectFlavor {
    Plugin,
    Host,
}

impl ProjectFlavor {
    /// The column representation stored in `projects.flavor`.
    pub fn as_str(self) -> &'static str {
        match self {
            Self::Plugin => "plugin",
            Self::Host => "host",
        }
    }

    /// Parse the column representation; anything else is `plugin`
    /// (defensive default for legacy rows).
    pub fn from_column(value: &str) -> Self {
        match value {
            "host" => Self::Host,
            _ => Self::Plugin,
        }
    }
}
```

2. Extend the `Project` struct (keep its existing derive/serde attributes):

```rust
pub struct Project {
    pub id: i64,
    pub name: String,
    pub created_at: String,
    pub flavor: ProjectFlavor,
    /// Row id of the designated host project (`projects.id`), when this
    /// plugin project checks against another project's host surfaces.
    pub host_project_id: Option<i64>,
}
```

3. Add three trait methods to `StoreOps` (after `create_project`, ~line 230):

```rust
    /// Create a project with an explicit flavor. `create_project` is the
    /// plugin-flavor shorthand kept for the many existing call sites;
    /// code that cares about the flavor calls this.
    async fn create_project_with_flavor(
        &self,
        name: &str,
        flavor: ProjectFlavor,
    ) -> Result<Project, StoreError>;

    /// Change a project's flavor. Unknown projects are not found.
    async fn set_project_flavor(
        &self,
        name: &str,
        flavor: ProjectFlavor,
    ) -> Result<Project, StoreError>;

    /// Set (or clear) the project's designated host project by NAME.
    /// `Some(host_name)` resolves the target row (unknown -> NotFound);
    /// designating the project itself is rejected (Conflict). Returns
    /// the updated project.
    async fn set_project_designation(
        &self,
        name: &str,
        host_project: Option<&str>,
    ) -> Result<Project, StoreError>;
```

4. MockStore (`mod test_support`):
   - Every `Project { ... }` literal (~line 445 and any others) gains `flavor: ProjectFlavor::Plugin, host_project_id: None`.
   - Move the body of MockStore's `create_project` (including the display/colour settings seeding it already does) into `create_project_with_flavor`, storing the passed flavor; `create_project` becomes a one-line delegate:

```rust
    async fn create_project(&self, name: &str) -> Result<Project, StoreError> {
        self.create_project_with_flavor(name, ProjectFlavor::Plugin).await
    }
```

   - Implement the two setters on MockStore:

```rust
    async fn set_project_flavor(
        &self,
        name: &str,
        flavor: ProjectFlavor,
    ) -> Result<Project, StoreError> {
        let mut projects = self.projects.lock().expect("projects mutex");
        let project = projects
            .iter_mut()
            .find(|project| project.name == name)
            .ok_or_else(|| StoreError::NotFound {
                entity: "project",
                key: name.to_string(),
            })?;
        project.flavor = flavor;
        Ok(project.clone())
    }

    async fn set_project_designation(
        &self,
        name: &str,
        host_project: Option<&str>,
    ) -> Result<Project, StoreError> {
        let mut projects = self.projects.lock().expect("projects mutex");
        let host_id = match host_project {
            None => None,
            Some(host_name) => {
                if host_name == name {
                    return Err(StoreError::Conflict {
                        entity: "project",
                        key: name.to_string(),
                    });
                }
                let host = projects
                    .iter()
                    .find(|project| project.name == host_name)
                    .ok_or_else(|| StoreError::NotFound {
                        entity: "project",
                        key: host_name.to_string(),
                    })?;
                Some(host.id)
            }
        };
        let project = projects
            .iter_mut()
            .find(|project| project.name == name)
            .ok_or_else(|| StoreError::NotFound {
                entity: "project",
                key: name.to_string(),
            })?;
        project.host_project_id = host_id;
        Ok(project.clone())
    }
```

   (Adapt lock/field names to the actual MockStore internals — it stores `Vec<Project>` behind a `Mutex`; keep the existing style.)

5. Add tests to `mod tests` in ops.rs (MockStore-based):

```rust
    #[tokio::test]
    async fn create_project_with_flavor_persists_flavor() {
        let store = MockStore::new();
        let host = store.create_project_with_flavor("host", ProjectFlavor::Host).await.unwrap();
        assert_eq!(host.flavor, ProjectFlavor::Host);
        let plugin = store.create_project("demo").await.unwrap();
        assert_eq!(plugin.flavor, ProjectFlavor::Plugin);
        assert_eq!(plugin.host_project_id, None);
    }

    #[tokio::test]
    async fn set_project_flavor_updates_the_row() {
        let store = MockStore::new();
        store.create_project("demo").await.unwrap();
        let updated = store.set_project_flavor("demo", ProjectFlavor::Host).await.unwrap();
        assert_eq!(updated.flavor, ProjectFlavor::Host);
        assert_eq!(store.get_project("demo").await.unwrap().flavor, ProjectFlavor::Host);
    }

    #[tokio::test]
    async fn designation_round_trips_and_rejects_self_and_unknown() {
        let store = MockStore::new();
        store.create_project("demo").await.unwrap();
        store.create_project("host").await.unwrap();

        let updated = store
            .set_project_designation("demo", Some("host"))
            .await
            .unwrap();
        assert_eq!(updated.host_project_id, Some(store.get_project("host").await.unwrap().id));

        assert!(matches!(
            store.set_project_designation("demo", Some("demo")).await.unwrap_err(),
            StoreError::Conflict { entity: "project", .. }
        ));
        assert!(matches!(
            store.set_project_designation("demo", Some("ghost")).await.unwrap_err(),
            StoreError::NotFound { entity: "project", .. }
        ));

        let cleared = store.set_project_designation("demo", None).await.unwrap();
        assert_eq!(cleared.host_project_id, None);
    }
```

**Verify:** `cargo test -p app store::ops`
**Commit:** `feat(store): add flavor and designation store operations`

---

## Batch 2: SQLite implementation (1 implementer)

### Task 2.1: SqliteStore — schema version 11, flavor ops, designation
**File:** `app/src/store/sqlite.rs`
**Test:** same file (`mod tests`)
**Depends:** 1.1, 1.2

1. Bump `LATEST_SCHEMA_VERSION` (line 22) to `11`.
2. Update the downgrade test (~line 858): `latest: 10` → `latest: 11`.
3. Rename `open_stamps_version_10_and_seeds_edge_kind_defaults` (~line 1018) to `open_stamps_version_11_and_seeds_edge_kind_defaults` and assert `version, 11`.
4. Add a private row struct + conversion (place above the `impl StoreOps` block):

```rust
/// Raw `projects` row: `flavor` stays a string here and is mapped
/// through `ProjectFlavor::from_column`, so `Project` itself needs no
/// sqlx derives for the enum.
#[derive(sqlx::FromRow)]
struct ProjectRow {
    id: i64,
    name: String,
    flavor: String,
    host_project_id: Option<i64>,
    created_at: String,
}

impl From<ProjectRow> for Project {
    fn from(row: ProjectRow) -> Self {
        Project {
            id: row.id,
            name: row.name,
            flavor: super::ops::ProjectFlavor::from_column(&row.flavor),
            host_project_id: row.host_project_id,
            created_at: row.created_at,
        }
    }
}
```

5. Rework `create_project` (lines 195-254) into the flavor-aware version. Keep the single transaction and the display/colour settings seeding exactly as they are; only the INSERT changes and the method splits:

```rust
    async fn create_project(&self, name: &str) -> Result<Project, StoreError> {
        self.create_project_with_flavor(name, super::ops::ProjectFlavor::Plugin).await
    }

    async fn create_project_with_flavor(
        &self,
        name: &str,
        flavor: super::ops::ProjectFlavor,
    ) -> Result<Project, StoreError> {
        // ... existing body of create_project, with the INSERT changed to:
        //   INSERT INTO projects (name, flavor, created_at) VALUES (?, ?, ?)
        // .bind(name).bind(flavor.as_str()).bind(now_rfc3339())
        // and the returned Project built with flavor + host_project_id: None.
    }
```

6. `list_projects` (256-263) and `get_project` (265-270): SELECT becomes
   `SELECT id, name, flavor, host_project_id, created_at FROM projects ...`
   and map through `ProjectRow` (`query_as::<_, ProjectRow>(...).fetch_all(...)` + `.into()` / `.fetch_optional(...)` + `.map(Project::from)`).

7. Implement the two setters (place after `get_project`):

```rust
    async fn set_project_flavor(
        &self,
        name: &str,
        flavor: super::ops::ProjectFlavor,
    ) -> Result<Project, StoreError> {
        let project = self.get_project(name).await?;
        sqlx::query("UPDATE projects SET flavor = ? WHERE id = ?")
            .bind(flavor.as_str())
            .bind(project.id)
            .execute(&self.pool)
            .await?;
        self.get_project(name).await
    }

    async fn set_project_designation(
        &self,
        name: &str,
        host_project: Option<&str>,
    ) -> Result<Project, StoreError> {
        let project = self.get_project(name).await?;
        let host_id = match host_project {
            None => None,
            Some(host_name) => {
                if host_name == name {
                    return Err(StoreError::Conflict {
                        entity: "project",
                        key: name.to_string(),
                    });
                }
                let host = self.get_project(host_name).await?;
                Some(host.id)
            }
        };
        sqlx::query("UPDATE projects SET host_project_id = ? WHERE id = ?")
            .bind(host_id)
            .bind(project.id)
            .execute(&self.pool)
            .await?;
        self.get_project(name).await
    }
```

8. Add tests to `mod tests`:

```rust
    #[tokio::test]
    async fn create_project_with_flavor_persists_flavor() {
        let dir = tempfile::tempdir().unwrap();
        let store = SqliteStore::open(dir.path()).await.unwrap();
        let host = store
            .create_project_with_flavor("hostdemo", super::super::ops::ProjectFlavor::Host)
            .await
            .unwrap();
        assert_eq!(host.flavor, super::super::ops::ProjectFlavor::Host);
        assert_eq!(host.host_project_id, None);
        assert_eq!(
            store.get_project("hostdemo").await.unwrap().flavor,
            super::super::ops::ProjectFlavor::Host
        );
    }

    #[tokio::test]
    async fn migration_0011_backfills_flavor_from_view_state() {
        let dir = tempfile::tempdir().unwrap();
        let store = SqliteStore::open(dir.path()).await.unwrap();
        let project = store.create_project("demo").await.unwrap();
        // Simulate the legacy marker written before the column existed.
        sqlx::query(
            "INSERT INTO project_view_state (project_id, data, created_at) VALUES (?, ?, ?)",
        )
        .bind(project.id)
        .bind(r#"{"flavor":"host"}"#)
        .bind("2026-01-01T00:00:00Z")
        .execute(&store.pool)
        .await
        .unwrap();
        sqlx::query("PRAGMA user_version = 10")
            .execute(&store.pool)
            .await
            .unwrap();
        drop(store);

        // Reopening runs migration 0011's backfill.
        let store = SqliteStore::open(dir.path()).await.unwrap();
        assert_eq!(
            store.get_project("demo").await.unwrap().flavor,
            super::super::ops::ProjectFlavor::Host
        );
    }

    #[tokio::test]
    async fn designation_round_trips_and_self_is_conflict() {
        let dir = tempfile::tempdir().unwrap();
        let store = SqliteStore::open(dir.path()).await.unwrap();
        store.create_project("demo").await.unwrap();
        store.create_project("host").await.unwrap();

        let updated = store
            .set_project_designation("demo", Some("host"))
            .await
            .unwrap();
        assert_eq!(
            updated.host_project_id,
            Some(store.get_project("host").await.unwrap().id)
        );
        assert!(matches!(
            store.set_project_designation("demo", Some("demo")).await.unwrap_err(),
            StoreError::Conflict { entity: "project", .. }
        ));
        assert!(matches!(
            store.set_project_designation("demo", Some("ghost")).await.unwrap_err(),
            StoreError::NotFound { entity: "project", .. }
        ));
    }

    #[tokio::test]
    async fn deleting_the_host_project_clears_designations() {
        let dir = tempfile::tempdir().unwrap();
        let store = SqliteStore::open(dir.path()).await.unwrap();
        store.create_project("demo").await.unwrap();
        store.create_project("host").await.unwrap();
        store
            .set_project_designation("demo", Some("host"))
            .await
            .unwrap();

        store.delete_project("host").await.unwrap();

        let demo = store.get_project("demo").await.unwrap();
        assert_eq!(
            demo.host_project_id, None,
            "ON DELETE SET NULL clears the designation"
        );
    }
```

**Verify:** `cargo test -p app store::sqlite`
**Commit:** `feat(store): persist project flavor and host designation`

---

## Batch 3: API endpoints (parallel — 4 implementers)

### Task 3.1: Error envelope gains optional `reason`
**File:** `app/src/api/error.rs`
**Test:** same file (`mod tests`)
**Depends:** none

1. Extend `ApiError` and `ErrorDetail`:

```rust
#[derive(Debug)]
pub struct ApiError {
    pub code: ApiErrorCode,
    pub message: String,
    /// Machine-readable sub-code for structured 404s (e.g.
    /// `unknown_project`, `no_surface_for_tag`); absent when the code
    /// alone is specific enough.
    pub reason: Option<String>,
}
```

```rust
#[derive(Debug, Serialize)]
pub struct ErrorDetail {
    pub code: String,
    pub message: String,
    #[serde(skip_serializing_if = "Option::is_none")]
    pub reason: Option<String>,
}
```

2. Constructors set `reason: None`; add:

```rust
    pub fn with_reason(
        code: ApiErrorCode,
        reason: impl Into<String>,
        message: impl Into<String>,
    ) -> Self {
        Self {
            code,
            message: message.into(),
            reason: Some(reason.into()),
        }
    }
```

   and update `body()` to pass `reason: self.reason.clone()`. Update the three existing constructors (`validation_error`, `not_found`, `conflict`, `internal`) to include `reason: None`.

3. Tests: extend `constructors_set_code_and_message` with `reason: None` assertions and add:

```rust
    #[tokio::test]
    async fn api_error_renders_optional_reason() {
        let response = ApiError::with_reason(
            ApiErrorCode::NotFound,
            "unknown_project",
            "project `ghost` not found",
        )
        .into_response();
        assert_eq!(response.status(), StatusCode::NOT_FOUND);
        let bytes = to_bytes(response.into_body(), usize::MAX).await.expect("read body");
        let body: serde_json::Value = serde_json::from_slice(&bytes).expect("parse body");
        assert_eq!(body["error"]["code"], "not_found");
        assert_eq!(body["error"]["reason"], "unknown_project");

        // Errors without a reason omit the key entirely.
        let plain = ApiError::not_found("missing").body();
        let value = serde_json::to_value(&plain).expect("serialize body");
        assert!(value["error"].get("reason").is_none());
    }
```

**Verify:** `cargo test -p app api::error`
**Commit:** `feat(api): add optional reason to the error envelope`

### Task 3.2: Projects endpoints — flavor on POST, PATCH, ProjectView fields
**File:** `app/src/api/projects.rs`
**Test:** same file (`mod tests`, lines 99-368)
**Depends:** 2.1, 3.1

1. Wire types:

```rust
#[derive(Debug, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct ProjectView {
    pub id: i64,
    pub name: String,
    pub created_at: String,
    pub flavor: crate::store::ops::ProjectFlavor,
    /// Name of the designated host project, or null.
    pub host_project: Option<String>,
}

#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct CreateProjectBody {
    pub name: String,
    #[serde(default)]
    pub flavor: Option<crate::store::ops::ProjectFlavor>,
}

/// PATCH body: `hostProject` distinguishes absent (keep) from null
/// (clear) via the `deserialize_some` pattern.
#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct UpdateProjectBody {
    #[serde(default)]
    pub flavor: Option<crate::store::ops::ProjectFlavor>,
    #[serde(default, deserialize_with = "deserialize_some")]
    pub host_project: Option<Option<String>>,
}

/// Serde helper: absent -> None (via `#[serde(default)]`), null ->
/// Some(None), value -> Some(Some(value)).
fn deserialize_some<'de, T, D>(deserializer: D) -> Result<Option<T>, D::Error>
where
    T: Deserialize<'de>,
    D: serde::Deserializer<'de>,
{
    Deserialize::deserialize(deserializer).map(Some)
}
```

2. Helpers (module level):

```rust
use crate::store::ops::{Project, StoreOps};
use super::error::ApiErrorCode;

/// Resolve a project's designated host project NAME from its row id
/// (`host_surfaces` keys by name; `host_project_id` is an integer id).
async fn designation_name(
    state: &AppState,
    project: &Project,
) -> Result<Option<String>, ApiError> {
    let Some(host_id) = project.host_project_id else {
        return Ok(None);
    };
    let all = state.store.list_projects().await?;
    Ok(all
        .iter()
        .find(|candidate| candidate.id == host_id)
        .map(|host| host.name.clone()))
}

fn to_view(project: Project, host_project: Option<String>) -> ProjectView {
    ProjectView {
        id: project.id,
        name: project.name,
        created_at: project.created_at,
        flavor: project.flavor,
        host_project,
    }
}
```

3. `create_project` handler (lines 52-69): switch the extractor to
   `Json(value): Json<serde_json::Value>` and parse manually so an
   invalid `flavor` renders the shared 400 envelope (view_state.rs
   precedent) instead of axum's plain-text rejection:

```rust
    let body: CreateProjectBody = serde_json::from_value(value)
        .map_err(|_| ApiError::validation_error(
            "project body must be { name: string, flavor?: \"plugin\" | \"host\" }",
        ))?;
    // ... existing trim/blank/MAX_NAME_LENGTH validation unchanged ...
    let flavor = body.flavor.unwrap_or(crate::store::ops::ProjectFlavor::Plugin);
    let project = state
        .store
        .create_project_with_flavor(&name, flavor)
        .await?;
    let host_project = designation_name(&state, &project).await?;
    Ok((StatusCode::CREATED, Json(to_view(project, host_project))).into_response())
```

   (Keep the existing duplicate-name 409 mapping via `StoreError` → `ApiError` conversion already used.)

4. `list_projects` handler: map every row through `to_view` with its
   `designation_name` (fetch the list once, resolve each id from it).

5. New PATCH handler:

```rust
/// Update a project's flavor and/or host-project designation.
/// 404 (reason `unknown_project`) for an unknown project; 400 for an
/// unknown host target or self-designation.
async fn update_project(
    State(state): State<AppState>,
    Path(name): Path<String>,
    Json(value): Json<serde_json::Value>,
) -> Result<Json<ProjectView>, ApiError> {
    let body: UpdateProjectBody = serde_json::from_value(value).map_err(|_| {
        ApiError::validation_error(
            "project update must be { flavor?: \"plugin\" | \"host\", hostProject?: string | null }",
        )
    })?;

    state.store.get_project(&name).await.map_err(|_| {
        ApiError::with_reason(
            ApiErrorCode::NotFound,
            "unknown_project",
            format!("project `{name}` not found"),
        )
    })?;

    if let Some(flavor) = body.flavor {
        state.store.set_project_flavor(&name, flavor).await?;
    }
    match body.host_project {
        None => {}
        Some(Some(host)) => {
            if host == name {
                return Err(ApiError::validation_error(
                    "a project cannot designate itself as its host project",
                ));
            }
            if state.store.get_project(&host).await.is_err() {
                return Err(ApiError::validation_error(format!(
                    "host project `{host}` does not exist"
                )));
            }
            state.store.set_project_designation(&name, Some(&host)).await?;
        }
        Some(None) => {
            state.store.set_project_designation(&name, None).await?;
        }
    }

    let project = state.store.get_project(&name).await?;
    let host_project = designation_name(&state, &project).await?;
    Ok(Json(to_view(project, host_project)))
}
```

6. Routes (lines 91-95): add the PATCH route:

```rust
    Router::new()
        .route("/api/projects", post(create_project).get(list_projects))
        .route(
            "/api/projects/{name}",
            axum::routing::patch(update_project).delete(delete_project),
        )
```

7. Tests (MockStore-based, follow the existing `test_app` helper in the file):
   - `create_project_with_flavor_host_returns_201` — POST `{"name":"hostdemo","flavor":"host"}` → 201, body `flavor == "host"`, `hostProject == null`.
   - `create_project_rejects_an_invalid_flavor_with_400` — POST `{"name":"x","flavor":"bogus"}` → 400, `error.code == "validation_error"`.
   - `patch_updates_flavor_and_designation` — create `demo`+`host`, PATCH demo `{"hostProject":"host"}` → 200 `hostProject == "host"`; PATCH `{"flavor":"host"}` → 200 `flavor == "host"`.
   - `patch_null_clears_the_designation` — PATCH `{"hostProject":null}` → `hostProject == null`; a follow-up PATCH `{"flavor":"host"}` must NOT clear it again (absent-vs-null semantics).
   - `patch_rejects_self_designation_and_unknown_target_with_400` — both → 400 `validation_error`.
   - `patch_of_unknown_project_is_404_with_reason` — 404, `error.code == "not_found"`, `error.reason == "unknown_project"`.
   - `list_returns_flavor_and_host_project` — GET list shows both fields.

**Verify:** `cargo test -p app api::projects`
**Commit:** `feat(api): add project flavor and designation endpoints`

### Task 3.3: Compat — hostProject param, hosts endpoint, reason codes
**File:** `app/src/api/compat.rs`
**Test:** same file (`mod tests`, lines 111-332)
**Depends:** 2.1, 3.1

1. Imports: add `serde::Serialize`, `crate::store::ops::{semver_sort_key, ProjectFlavor}` (semver_sort_key is `pub(crate)` at ops.rs:105), `std::cmp::Reverse`.

2. `CompatQuery` (lines 24-33) gains:

```rust
    /// Explicit host project whose surfaces are checked; overrides the
    /// project's designation and the legacy same-project fallback.
    pub host_project: Option<String>,
```

3. Add the resolution helper (module level):

```rust
/// Resolve the project NAME whose host surfaces a check uses, in the
/// design's order: explicit `hostProject` param -> the project's
/// designated host project -> the project itself (legacy same-project
/// behaviour, preserved for existing clients and tests).
async fn resolve_surface_project(
    state: &AppState,
    project: &crate::store::ops::Project,
    explicit: Option<&str>,
) -> Result<String, ApiError> {
    if let Some(host_name) = explicit {
        state.store.get_project(host_name).await.map_err(|_| {
            ApiError::with_reason(
                ApiErrorCode::NotFound,
                "unknown_project",
                format!("host project `{host_name}` not found"),
            )
        })?;
        return Ok(host_name.to_string());
    }
    if let Some(host_id) = project.host_project_id {
        let all = state.store.list_projects().await?;
        if let Some(host) = all.iter().find(|candidate| candidate.id == host_id) {
            return Ok(host.name.clone());
        }
    }
    Ok(project.name.clone())
}
```

4. Rework `get_compat` (lines 41-90): after loading `project` and
   `snapshot`, resolve the surface project, then fetch its surfaces once
   and map both tags through it (replaces the `surface_of` closure's
   per-call `list_host_surfaces`):

```rust
    let surface_project = resolve_surface_project(&state, &project, query.host_project.as_deref()).await?;
    let surfaces = state.store.list_host_surfaces(&surface_project).await?;
    if surfaces.is_empty() {
        return Err(ApiError::with_reason(
            ApiErrorCode::NotFound,
            "no_host_project",
            format!("no host surface data for `{surface_project}`"),
        ));
    }
    let surface_of = |tag: Option<String>| {
        let surfaces = &surfaces;
        async move {
            match tag {
                None => Ok(None),
                Some(tag) => {
                    let row = surfaces
                        .iter()
                        .find(|surface| surface.tag == tag)
                        .ok_or_else(|| {
                            ApiError::with_reason(
                                ApiErrorCode::NotFound,
                                "no_surface_for_tag",
                                format!("host surface for tag `{tag}` not found"),
                            )
                        })?;
                    Ok::<_, ApiError>(Some(HostSurfaceData {
                        tag: row.tag.clone(),
                        tools: row.tools.clone(),
                        events: row.events.clone(),
                        config: row.config.clone(),
                        conditional_tools: row.conditional_tools.clone(),
                        browser_tools: row.browser_tools.clone(),
                    }))
                }
            }
        }
    };
```

   The rest of `get_compat` (host/older extraction + `compat::check`) is unchanged. Existing tests stay green: they assert only `error.code == "not_found"`.

5. Hosts endpoint (new, above `routes()`):

```rust
/// Query parameters of `GET /api/projects/{name}/compat/hosts`.
#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct CompatHostsQuery {
    /// Plugin version label the check will run for (drives sdkRange).
    pub version: String,
}

/// Host-surface metadata for the compat panel: the designated host
/// project (null when none), its tags semver-first, and the suggested
/// tag to check against.
#[derive(Debug, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct CompatHostsView {
    pub sdk_range: Option<String>,
    pub host_project: Option<String>,
    pub tags: Vec<String>,
    pub suggested_tag: Option<String>,
}

/// Host-surface metadata for a project's compat check. Uses the
/// project's designation only (no legacy same-project fallback): a
/// plugin project without a designation reports `hostProject: null`
/// and an empty tag list, which the UI renders as the
/// "designate a host project" state.
async fn get_compat_hosts(
    State(state): State<AppState>,
    Path(name): Path<String>,
    Query(query): Query<CompatHostsQuery>,
) -> Result<Json<CompatHostsView>, ApiError> {
    let project = state.store.get_project(&name).await.map_err(|_| {
        ApiError::with_reason(
            ApiErrorCode::NotFound,
            "unknown_project",
            format!("project `{name}` not found"),
        )
    })?;
    state
        .store
        .get_version(&name, &query.version)
        .await
        .map_err(|_| {
            ApiError::with_reason(
                ApiErrorCode::NotFound,
                "unknown_version",
                format!("version `{}` not found", query.version),
            )
        })?;

    let host_project = designation_name(&state, &project).await?;
    let mut tags: Vec<String> = match &host_project {
        Some(host) => state
            .store
            .list_host_surfaces(host)
            .await?
            .into_iter()
            .map(|surface| surface.tag)
            .collect(),
        None => Vec::new(),
    };
    // Semver-first, newest first (same ordering the versions list uses).
    tags.sort_by_key(|tag| Reverse(semver_sort_key(tag)));
    let suggested_tag = tags.first().cloned();
    let sdk_range = plugin_sdk_range(&state, &name, &query.version).await;
    Ok(Json(CompatHostsView {
        sdk_range,
        host_project,
        tags,
        suggested_tag,
    }))
}
```

   (`designation_name` is defined in `super::projects` — import it:
   `use super::projects::designation_name;` and make it `pub(crate)` in
   projects.rs.)

6. Routes (line 105-107):

```rust
pub fn routes() -> Router<AppState> {
    Router::new()
        .route("/api/projects/{name}/compat", get(get_compat))
        .route("/api/projects/{name}/compat/hosts", get(get_compat_hosts))
}
```

7. Tests (add to `mod tests`; reuse the existing fixtures):
   - `hosts_returns_tags_semver_first_with_suggested_tag` — upsert surfaces `v2.3.0`, `v2.6.7`, `v2.10.0` on `demo`; GET `/api/projects/demo/compat/hosts?version=v2.6.7` → 200, `tags == ["v2.10.0","v2.6.7","v2.3.0"]`, `suggestedTag == "v2.10.0"`, `hostProject == null`.
   - `hosts_resolves_the_designated_host_project` — create `host` project, upsert surfaces on `host`, set designation (via `store.set_project_designation("demo", Some("host"))`), GET hosts on `demo` → `hostProject == "host"`, tags from `host`.
   - `hosts_without_designation_reports_null_host_project` — `hostProject == null`, `tags == []`, `suggestedTag == null`.
   - `hosts_of_unknown_version_is_404_with_reason` — `error.reason == "unknown_version"`.
   - `compat_uses_an_explicit_host_project_param` — surfaces on project `host`, none on `demo`; GET `/api/projects/demo/compat?version=v2.6.7&tag=v2.6.7&hostProject=host` → 200 verdict computed against `host`'s surface.
   - `compat_uses_the_designation_when_no_param_is_given` — same setup but designation set, no `hostProject` param → 200.
   - `compat_unknown_host_project_param_is_404_with_reason` — `hostProject=ghost` → 404, `error.reason == "unknown_project"`.
   - `compat_missing_tag_reports_no_surface_for_tag_reason` — existing surfaces but unknown tag → 404, `error.reason == "no_surface_for_tag"`.

**Verify:** `cargo test -p app api::compat`
**Commit:** `feat(api): resolve compat host surfaces cross-project`

### Task 3.4: Rescan endpoint (new module)
**File:** `app/src/api/rescan.rs` (new)
**Test:** same file (`mod tests`)
**Depends:** 2.1, 3.1

Create the module:

```rust
// app/src/api/rescan.rs
//
// Host-surface rescan endpoint: re-scans every stored version's source
// tree of a project and upserts the host surfaces found there. Built
// for host projects whose surfaces were imported before the scanner
// gained facets: one POST refreshes every tag without re-uploading.
// Per-tag outcomes are reported individually; the request never fails
// wholesale and is idempotent (upsert semantics).

use axum::extract::{Path, State};
use axum::routing::post;
use axum::{Json, Router};
use serde::Serialize;

use crate::adapters::{Adapter, OpenCodeAdapter};
use crate::store::ops::StoreOps;

use super::error::{ApiError, ApiErrorCode};
use super::source::resolve_tree_dir;

// --- Wire types ---

/// Outcome of one tag's rescan.
#[derive(Debug, Serialize)]
#[serde(rename_all = "snake_case")]
pub enum RescanOutcome {
    /// The tree was scanned and the host surface upserted.
    Ok,
    /// The version has no on-disk source tree.
    MissingTree,
    /// The scanner failed on the tree.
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

/// Response of `POST /api/projects/{name}/rescan`.
#[derive(Debug, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct RescanResponse {
    pub results: Vec<RescanOutcomeView>,
}

// --- Handler ---

/// Re-scan every stored version's source tree and upsert the host
/// surfaces found. Unknown projects are not found; everything else is
/// reported per tag.
async fn rescan_project(
    State(state): State<AppState>,
    Path(name): Path<String>,
) -> Result<Json<RescanResponse>, ApiError> {
    state.store.get_project(&name).await.map_err(|_| {
        ApiError::with_reason(
            ApiErrorCode::NotFound,
            "unknown_project",
            format!("project `{name}` not found"),
        )
    })?;

    let versions = state.store.list_versions(&name).await?;
    let mut results = Vec::new();
    for summary in versions {
        let outcome = match state.store.get_version(&name, &summary.label).await {
            Err(error) => RescanOutcomeView {
                label: summary.label,
                outcome: RescanOutcome::ScanError,
                error: Some(error.to_string()),
            },
            Ok(version) => match resolve_tree_dir(&state, &version.source_tree) {
                Err(error) => RescanOutcomeView {
                    label: summary.label,
                    outcome: RescanOutcome::MissingTree,
                    error: Some(error.to_string()),
                },
                Ok(tree) if !tree.is_dir() => RescanOutcomeView {
                    label: summary.label,
                    outcome: RescanOutcome::MissingTree,
                    error: None,
                },
                Ok(tree) => match OpenCodeAdapter::scan_host_surface(&tree, &summary.label) {
                    Ok(surface) => {
                        let stored = state
                            .store
                            .upsert_host_surface(&name, &surface)
                            .await;
                        match stored {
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

/// Rescan routes: `POST /api/projects/{name}/rescan`.
pub fn routes() -> Router<AppState> {
    Router::new().route("/api/projects/{name}/rescan", post(rescan_project))
}

// --- Tests ---

#[cfg(test)]
mod tests {
    use std::sync::Arc;

    use axum::body::{to_bytes, Body};
    use axum::http::{Request, StatusCode};
    use axum::response::Response;
    use serde_json::Value;
    use tower::ServiceExt;

    use crate::adapters::opencode::OpenCodeAdapter;
    use crate::api::AppState;
    use crate::importer::archive::ArchiveLimits;
    use crate::importer::jobs::JobManager;
    use crate::store::ops::test_support::MockStore;
    use crate::store::ops::{NewVersion, StoreOps};
    use crate::model::{Component, Provenance, Snapshot, content_hash};
    use std::collections::BTreeMap;

    fn test_app() -> (axum::Router, Arc<dyn StoreOps>, tempfile::TempDir) {
        let store: Arc<dyn StoreOps> = Arc::new(MockStore::new());
        let trees = tempfile::tempdir().expect("tempdir");
        let state = AppState {
            store: store.clone(),
            jobs: Arc::new(JobManager::new(
                store.clone(),
                trees.path().to_path_buf(),
                ArchiveLimits {
                    max_size_bytes: 64 * 1024 * 1024,
                    max_files: 1_000,
                },
            )),
            kinds: Arc::new(OpenCodeAdapter.kinds()),
        };
        let router = super::routes().with_state(state);
        (router, store, trees)
    }

    fn post_json(uri: &str) -> Request<Body> {
        Request::builder()
            .method("POST")
            .uri(uri)
            .body(Body::empty())
            .expect("build request")
    }

    async fn body_json(response: Response) -> Value {
        let bytes = to_bytes(response.into_body(), usize::MAX).await.expect("read body");
        serde_json::from_slice(&bytes).expect("parse body")
    }

    fn snapshot(label: &str) -> Snapshot {
        Snapshot::new(
            Provenance {
                adapter: "test".to_string(),
                schema_version: 1,
                label: label.to_string(),
            },
            vec![Component {
                id: "tool:read".to_string(),
                kind: "tool".to_string(),
                name: "read".to_string(),
                content_hash: content_hash("read"),
                source_path: "src/tool/read.ts".to_string(),
                metadata: BTreeMap::new(),
                raw_content: "export const read = tool({});".to_string(),
            }],
            vec![],
        )
        .expect("valid snapshot")
    }

    /// Seed one version whose source_tree points at `tree_path`
    /// (absolute paths bypass the JobManager trees root, mirroring
    /// production rows).
    async fn seed_version(
        store: &Arc<dyn StoreOps>,
        project: &str,
        label: &str,
        tree_path: &std::path::Path,
    ) {
        store.create_project(project).await.expect("create project");
        store
            .insert_version(
                project,
                NewVersion {
                    label: label.to_string(),
                    source: "archive".to_string(),
                    snapshot: snapshot(label),
                    source_tree: tree_path.to_string_lossy().to_string(),
                },
            )
            .await
            .expect("insert version");
    }

    /// A minimal OpenCode host tree on disk: the same shape the
    /// importer's `host_zip()` fixture extracts (see
    /// `app/src/importer/jobs.rs:506-520`).
    fn write_host_tree(root: &std::path::Path) {
        let tool = root.join("packages/core/src/tool/plugin");
        std::fs::create_dir_all(&tool).expect("create host tree dirs");
        std::fs::write(tool.join("read.ts"), "export const name = \"read\";\n")
            .expect("write host tool declaration");
    }

    #[tokio::test]
    async fn rescan_of_unknown_project_is_404_with_reason() {
        let (app, _store, _trees) = test_app();
        let response = app.oneshot(post_json("/api/projects/ghost/rescan")).await.expect("response");
        assert_eq!(response.status(), StatusCode::NOT_FOUND);
        let body = body_json(response).await;
        assert_eq!(body["error"]["code"], "not_found");
        assert_eq!(body["error"]["reason"], "unknown_project");
    }

    #[tokio::test]
    async fn rescan_reports_missing_tree_per_tag() {
        let (app, store, trees) = test_app();
        let ghost_tree = trees.path().join("demo").join("v1.0.0"); // never created
        seed_version(&store, "demo", "v1.0.0", &ghost_tree).await;

        let response = app.oneshot(post_json("/api/projects/demo/rescan")).await.expect("response");
        assert_eq!(response.status(), StatusCode::OK);
        let body = body_json(response).await;
        let results = body["results"].as_array().expect("results array");
        assert_eq!(results.len(), 1);
        assert_eq!(results[0]["label"], "v1.0.0");
        assert_eq!(results[0]["outcome"], "missing_tree");
    }

    #[tokio::test]
    async fn rescan_scans_host_trees_and_upserts_surfaces() {
        let (app, store, trees) = test_app();
        let tree = trees.path().join("hostdemo").join("v0.1.0");
        write_host_tree(&tree);
        seed_version(&store, "hostdemo", "v0.1.0", &tree).await;

        let response = app.oneshot(post_json("/api/projects/hostdemo/rescan")).await.expect("response");
        assert_eq!(response.status(), StatusCode::OK);
        let body = body_json(response).await;
        let results = body["results"].as_array().expect("results array");
        assert_eq!(results.len(), 1);
        assert_eq!(results[0]["outcome"], "ok", "body: {body}");

        let surfaces = store.list_host_surfaces("hostdemo").await.unwrap();
        assert_eq!(surfaces.len(), 1);
        assert_eq!(surfaces[0].tag, "v0.1.0");
        assert_eq!(surfaces[0].tools, vec!["read".to_string()]);

        // Idempotent: a second rescan upserts over the same row.
        let again = app.oneshot(post_json("/api/projects/hostdemo/rescan")).await.expect("response");
        assert_eq!(again.status(), StatusCode::OK);
        let surfaces = store.list_host_surfaces("hostdemo").await.unwrap();
        assert_eq!(surfaces.len(), 1);
    }

    #[tokio::test]
    async fn rescan_reports_scan_error_for_non_host_trees() {
        let (app, store, trees) = test_app();
        let tree = trees.path().join("demo").join("v1.0.0");
        std::fs::create_dir_all(&tree).expect("create non-host tree");
        std::fs::write(tree.join("random.txt"), "no markers\n").expect("write file");
        seed_version(&store, "demo", "v1.0.0", &tree).await;

        let response = app.oneshot(post_json("/api/projects/demo/rescan")).await.expect("response");
        assert_eq!(response.status(), StatusCode::OK);
        let body = body_json(response).await;
        let results = body["results"].as_array().expect("results array");
        assert_eq!(results[0]["outcome"], "scan_error");
        assert!(results[0]["error"].is_string());
    }
}
```

Notes:
- `scan_host_surface` is called exactly as `host_scan_store` does in `app/src/importer/jobs.rs:347-362` (`OpenCodeAdapter::scan_host_surface(&tree_dir, &label)`); adjust the call/imports if the actual signature differs (check `crate::adapters::Adapter`).
- `resolve_tree_dir` comes from `super::source` (same import `compat.rs` uses); match its real error type when formatting `error.to_string()`.
- A project with zero versions returns `{"results": []}` — valid and idempotent.

**Verify:** `cargo test -p app api::rescan`
**Commit:** `feat(api): add host-surface rescan endpoint`

### Task 3.5: Wire the rescan module into the router
**Files:** `app/src/api/mod.rs`, `app/src/routes.rs`
**Test:** none (covered by 3.4 + final verification)
**Depends:** 3.4

1. `app/src/api/mod.rs` — add after line 21 (`pub mod compat;`):

```rust
pub mod rescan;
```

2. `app/src/routes.rs` — in `build()` (lines 36-51), merge the rescan
   router exactly like the compat router is merged:

```rust
        .merge(crate::api::rescan::routes())
```

**Verify:** `cargo test -p app api::rescan && cargo check` (workspace check from repo root)
**Commit:** `feat(api): mount the rescan router`

---

## Batch 4: Importer (1 implementer)

### Task 4.1: detect_scan_store reads the flavor column
**File:** `app/src/importer/jobs.rs`
**Test:** same file (`mod tests`, line 458+)
**Depends:** 2.1

1. In `detect_scan_store` (lines 278-306), replace the view-state read
   (lines ~297-300) with the project column:

```rust
        // The flavor is a first-class project column (migration 0011);
        // the legacy view-state key {"flavor": "host"} is dead data.
        let project = self
            .store
            .get_project(project_name)
            .await
            .map_err(|error| (Step::Detect, error.to_string()))?;
        let flavor = match project.flavor {
            crate::store::ops::ProjectFlavor::Plugin => Flavor::Plugin,
            crate::store::ops::ProjectFlavor::Host => Flavor::Host,
        };
```

   Keep the local `Flavor` enum (lines 76-80) and the `match flavor`
   dispatch unchanged. Adapt the error tuple to the function's actual
   error shape (it already returns step-tagged failures).

2. Update the module doc comment (lines 71-75): the flavor is read from
   `projects.flavor`, not the view-state document.

3. Tests: `host_flavor_import_stores_host_surface` (lines 652-674) —
   replace the view-state seeding with:

```rust
        store
            .create_project_with_flavor("hostdemo", crate::store::ops::ProjectFlavor::Host)
            .await
            .unwrap();
```

   (drop the `set_project_view_state` call). Grep the whole test module
   for `"flavor"` to catch any other view-state seeding and convert it
   the same way.

4. Add one regression test:

```rust
    #[tokio::test]
    async fn plugin_flavor_is_the_default_for_new_projects() {
        let (store, manager, _trees) = setup();
        store.create_project("demo").await.unwrap();

        let id = manager.start_archive_import("demo", "v0.1.0", "archive", plugin_zip());
        let view = wait_until_terminal(&manager, &id).await;

        assert_eq!(view.status, JobStatus::Succeeded, "error: {:?}", view.error);
        // A plugin import stores a version row; a host import would not.
        assert_eq!(store.list_versions("demo").await.unwrap().len(), 1);
        assert!(store.list_host_surfaces("demo").await.unwrap().is_empty());
    }
```

**Verify:** `cargo test -p app importer::jobs`
**Commit:** `feat(importer): read project flavor from the store column`

---

## Batch 5: UI foundation (parallel — 2 implementers)

All UI commands run from `app/ui`. UI tests run with `bun test <file>`.

### Task 5.1: Wire types — ProjectView fields, CompatHostsView, RescanResponse
**File:** `app/ui/src/shared/types/atlas.ts`
**Test:** none (types only; consumers compile in later tasks)
**Depends:** none

1. Extend `ProjectView` (lines 8-12):

```typescript
/** A project as served by the projects endpoints. */
export interface ProjectView {
  id: number;
  name: string;
  createdAt: string;
  /** Which pipeline the project uses; `host` projects store host surfaces. */
  flavor: 'plugin' | 'host';
  /** Name of the designated host project, or null. */
  hostProject: string | null;
}
```

2. Add (near the compat types — search `CompatReport` in the file and
   place these next to them):

```typescript
/** Host-surface metadata for the compat panel, as served by
    `GET /api/projects/{name}/compat/hosts`. */
export interface CompatHostsView {
  sdkRange: string | null;
  hostProject: string | null;
  /** Host tags, semver-first (newest first). */
  tags: string[];
  /** The tag the panel preselects (highest tag), or null. */
  suggestedTag: string | null;
}

/** One tag's outcome of `POST /api/projects/{name}/rescan`. */
export interface RescanOutcomeView {
  label: string;
  outcome: 'ok' | 'missing_tree' | 'scan_error';
  error?: string;
}

/** Response of `POST /api/projects/{name}/rescan`. */
export interface RescanResponse {
  results: RescanOutcomeView[];
}
```

**Verify:** `bun run typecheck` (or `bunx tsc --noEmit` — use the repo's
existing typecheck script; if none, `bun build src` is enough)
**Commit:** `feat(ui): add flavor and compat-hosts wire types`

### Task 5.2: http-client — expose the error `reason`
**File:** `app/ui/src/shared/services/http-client.ts`
**Test:** none (thin transport; covered indirectly by compat-panel tests)
**Depends:** none

1. Extend `ApiError` (lines 21-30):

```typescript
export class ApiError extends Error {
  readonly code: ApiErrorCode;
  readonly status: number;
  /** Machine-readable sub-code from the backend envelope
      (`error.reason`), e.g. `unknown_project`, `no_surface_for_tag`. */
  readonly reason: string | null;

  constructor(code: ApiErrorCode, message: string, status: number, reason: string | null = null) {
    super(message);
    this.code = code;
    this.status = status;
    this.reason = reason;
  }
}
```

2. In the error-body parsing (~lines 43, 90-118): extend the body type
   with `reason?: string` and pass it through:

```typescript
  error?: { code?: string; message?: string; reason?: string };
```

```typescript
  return new ApiError(code, message, response.status, body.error?.reason ?? null);
```

   (When the body is non-JSON the reason stays `null`.)

**Verify:** `bun run typecheck`
**Commit:** `feat(ui): surface structured error reasons in ApiError`

---

## Batch 6: API client (1 implementer)

### Task 6.1: atlas-api wrappers
**File:** `app/ui/src/shared/services/atlas-api.ts`
**Test:** none (thin wrappers; consumers mock this seam)
**Depends:** 5.1, 5.2

1. Imports: add `CompatHostsView`, `ProjectFlavor`, `RescanResponse` to
   the type import list (`ProjectFlavor` — add to atlas.ts in 5.1 as
   `export type ProjectFlavor = 'plugin' | 'host';` and use it in
   `ProjectView.flavor`).

2. `createProject` (lines 36-42) gains an optional flavor:

```typescript
/** Create a project; 409 on a duplicate name, 400 on a bad name or
    flavor. */
export function createProject(name: string, flavor?: ProjectFlavor): Promise<ProjectView> {
  return apiFetch<ProjectView>('/api/projects', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(flavor !== undefined ? { name, flavor } : { name }),
  });
}
```

3. New wrappers (place after `deleteProject`):

```typescript
/** Update a project's flavor and/or host-project designation.
    `hostProject: null` clears the designation; `undefined` keeps it. */
export function updateProject(
  project: string,
  changes: { flavor?: ProjectFlavor; hostProject?: string | null }
): Promise<ProjectView> {
  return apiFetch<ProjectView>(`/api/projects/${encodeURIComponent(project)}`, {
    method: 'PATCH',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(changes),
  });
}

/** Re-scan every stored version's source tree and upsert host
    surfaces. Never fails wholesale; per-tag outcomes are reported. */
export function rescanProject(project: string): Promise<RescanResponse> {
  return apiFetch<RescanResponse>(
    `/api/projects/${encodeURIComponent(project)}/rescan`,
    { method: 'POST' }
  );
}
```

4. `getCompat` (lines 131-144) gains the explicit host override:

```typescript
/** Check a plugin version against the host surface of `tag`, using
 * the surface of `olderTag` (when given) to derive rename
 * suggestions. `hostProject` overrides the project's designated host
 * project. 404 when the project, version or host surface is unknown. */
export function getCompat(
  project: string,
  version: string,
  tag: string,
  olderTag?: string,
  hostProject?: string
): Promise<CompatReport> {
  const params = new URLSearchParams({ version, tag });
  if (olderTag !== undefined) {
    params.set('olderTag', olderTag);
  }
  if (hostProject !== undefined) {
    params.set('hostProject', hostProject);
  }
  return apiFetch<CompatReport>(
    `/api/projects/${encodeURIComponent(project)}/compat?${params}`
  );
}
```

5. New hosts wrapper (place after `getCompat`):

```typescript
/** Fetch a project's host-surface metadata for the compat panel: the
    designated host project, its tags (semver-first) and the suggested
    tag. 404 (reason `unknown_version`) for an unknown version. */
export function getCompatHosts(
  project: string,
  version: string
): Promise<CompatHostsView> {
  const params = new URLSearchParams({ version });
  return apiFetch<CompatHostsView>(
    `/api/projects/${encodeURIComponent(project)}/compat/hosts?${params}`
  );
}
```

**Verify:** `bun run typecheck`
**Commit:** `feat(ui): add compat-hosts, patch and rescan API wrappers`

---

## Batch 7: Compat panel + projects controller (parallel — 2 implementers)

### Task 7.1: compat-panel — host-tag select + reason-specific empty states
**File:** `app/ui/src/features/versions/components/compat-panel.ts`
**Test:** `app/ui/src/features/versions/components/compat-panel.test.ts` (exists — extend)
**Depends:** 6.1

1. Props: drop `tag` and `olderTag` (lines 70-76). The panel now owns
   the host-tag selection internally. Keep `project` and `version`.

2. New state:

```typescript
  /** Host metadata from the hosts endpoint; null while loading or
      after a fatal error. */
  @state() private hosts: CompatHostsView | null = null;

  /** The host tag whose surface is checked (defaults to the
      suggested tag once hosts arrive). */
  @state() private selectedTag: string | null = null;

  /** The adjacent older host tag, derived as the greatest tag strictly
      below the selected one. */
  @state() private olderTag: string | null = null;

  /** Structured 404 reason from the last failed report fetch
      (`no_host_project`, `no_surface_for_tag`, ...). */
  @state() private notFoundReason: string | null = null;
```

3. Fetch flow in `willUpdate` / `requestReport`:
   - On `project`/`version` change: fetch `getCompatHosts(project, version)`.
     - 404 with reason `unknown_version` → muted hint "No such version".
     - Other errors → error line.
   - When hosts arrive: `selectedTag = hosts.suggestedTag ?? hosts.tags[0] ?? null`;
     recompute `olderTag` = greatest tag strictly below `selectedTag`
     (tags are semver-first, so it is the next entry after the selected
     one in the list):

```typescript
  private deriveOlderTag(tag: string | null): string | null {
    if (this.hosts === null || tag === null) return null;
    const index = this.hosts.tags.indexOf(tag);
    return index >= 0 && index + 1 < this.hosts.tags.length
      ? this.hosts.tags[index + 1]
      : null;
  }
```

   - When `selectedTag` is non-null: fetch the report via
     `getCompat(project, version, selectedTag, olderTag ?? undefined)`.
   - Report 404 handling: store `err.reason` in `notFoundReason`
     (`ApiError.reason` from Task 5.2) instead of a boolean.

4. Render:
   - When `hosts !== null && hosts.hostProject === null && hosts.tags.length === 0`:
     muted hint `msg('Designate a host project to check compatibility.')`
     (the `no_host_project` state).
   - When `hosts !== null && hosts.tags.length > 0`: render a
     `<ui-select>` (already used elsewhere, e.g. projects-page) or a
     native `<select>` listing `hosts.tags`, bound to `selectedTag`;
     changing it recomputes `olderTag` and re-requests the report.
   - Empty states by reason:

```typescript
  private renderNotFound(): TemplateResult {
    switch (this.notFoundReason) {
      case 'no_host_project':
        return html`<p class="hint">
          ${msg('Designate a host project to check compatibility.')}
        </p>`;
      case 'no_surface_for_tag':
        return html`<p class="hint">
          ${msg('No host surface data for this tag.')}
        </p>`;
      case 'unknown_version':
        return html`<p class="hint">${msg('No such version.')}</p>`;
      default:
        return html`<p class="hint">
          ${msg('No host surface data for this tag.')}
        </p>`;
    }
  }
```

   - Keep the existing report rendering (header badge, sdk-range,
     facets, notes) unchanged.

5. Tests (`compat-panel.test.ts` — follow its existing mocking pattern
   for `atlas-api`): add cases for
   - hosts with tags → select renders, suggested tag preselected, report requested with that tag;
   - picking another tag re-requests with `olderTag` = next-lower tag;
   - `hostProject: null` + empty tags → "designate a host project" hint;
   - report 404 reason `no_surface_for_tag` → "No host surface data for this tag." hint;
   - report 404 reason `no_host_project` → designate hint.

**Verify:** `bun test src/features/versions/components/compat-panel.test.ts`
**Commit:** `feat(ui): pick host tags in the compat panel`

### Task 7.2: projects.controller — updateProject dep + flavor on create
**File:** `app/ui/src/pages/projects.controller.ts`
**Test:** `app/ui/src/pages/projects.controller.test.ts` (exists — extend)
**Depends:** 6.1

1. `ProjectsDeps` (lines 71-107) gains:

```typescript
  updateProject: (
    name: string,
    changes: { flavor?: ProjectFlavor; hostProject?: string | null }
  ) => Promise<ProjectView>;
```

   and `createProject` becomes `(name: string, flavor?: ProjectFlavor) => Promise<ProjectView>`.
   `defaultDeps()` wires both to the atlas-api functions.

2. `ImportRequest` (lines 62-68) gains:

```typescript
  /** Flavor for a newly created project (ignored for existing ones). */
  flavor?: ProjectFlavor;
```

3. `create` (lines 207-213) passes the flavor through:

```typescript
  private async create(name: string, flavor?: ProjectFlavor): Promise<void> {
    const project = await this.deps.createProject(name, flavor);
    this.projects = [...this.projects, project].sort((a, b) =>
      a.name.localeCompare(b.name)
    );
    this.host.requestUpdate();
  }
```

   and `startImport` (line 348-351) calls `await this.create(request.project, request.flavor);`.

4. New public method (after `remove`):

```typescript
  /**
   * Update a project's flavor and/or host-project designation. Throws
   * on failure (404 unknown project, 400 invalid target) so the caller
   * can show the error inline; on success the project row in the list
   * is replaced with the updated view.
   */
  async updateProject(
    name: string,
    changes: { flavor?: ProjectFlavor; hostProject?: string | null }
  ): Promise<void> {
    const updated = await this.deps.updateProject(name, changes);
    this.projects = this.projects.map((project) =>
      project.name === updated.name ? updated : project
    );
    this.host.requestUpdate();
  }
```

5. Tests (`projects.controller.test.ts`): add cases for
   - `updateProject` replaces the row in `projects` and requests update;
   - `updateProject` rejection propagates (mock rejects);
   - `startImport` with `flavor: 'host'` calls `createProject(name, 'host')`.

**Verify:** `bun test src/pages/projects.controller.test.ts`
**Commit:** `feat(ui): add project update and flavored creation to controller`

---

## Batch 8: Pages + import dialog (parallel — 3 implementers)

### Task 8.1: atlas-page — stop passing plugin labels as host tags
**File:** `app/ui/src/pages/atlas-page.ts`
**Test:** `app/ui/src/pages/atlas-page.test.ts` (exists — extend)
**Depends:** 7.1

`renderCompatPanel` (lines 103-119) becomes:

```typescript
  /** The compat panel below the compare area, shown only while both
      diff sides are designated; the panel fetches its own hosts and
      report. */
  private renderCompatPanel(state: AtlasController): TemplateResult | typeof nothing {
    const compareA = state.compareA;
    const compareB = state.compareB;
    if (!this.showCompat || compareA === null || compareB === null) {
      return nothing;
    }
    return html`
      <div class="compat">
        <compat-panel
          .project=${this.projectId}
          .version=${compareB}
        ></compat-panel>
      </div>
    `;
  }
```

The plugin labels `compareA`/`compareB` are version labels, not host
tags — the panel derives host tags from the hosts endpoint itself.

Tests (`atlas-page.test.ts`): update any assertion that read
`.tag`/`.olderTag` off the rendered `<compat-panel>`; assert only
`.project` and `.version` are set.

**Verify:** `bun test src/pages/atlas-page.test.ts`
**Commit:** `fix(ui): stop passing plugin labels as compat host tags`

### Task 8.2: projects-page — per-card settings dialog
**File:** `app/ui/src/pages/projects-page.ts`
**Test:** `app/ui/src/pages/projects-page.test.ts` (exists — extend)
**Depends:** 7.2

1. New state (next to the delete-dialog state, lines 63-66):

```typescript
  // Per-project settings dialog state: flavor + host designation.
  @state() private settingsTarget: ProjectView | null = null;
  @state() private savingSettings = false;
  @state() private settingsError = '';
  @state() private draftFlavor: ProjectFlavor = 'plugin';
  @state() private draftHostProject: string | null = null;
```

2. Open/close/save handlers (next to `openDeleteModal`):

```typescript
  private openSettingsModal(project: ProjectView): void {
    this.settingsTarget = project;
    this.draftFlavor = project.flavor;
    this.draftHostProject = project.hostProject;
    this.settingsError = '';
  }

  private closeSettingsModal(): void {
    this.settingsTarget = null;
    this.settingsError = '';
  }

  private async submitSettings(): Promise<void> {
    if (!this.settingsTarget) return;
    this.settingsError = '';
    this.savingSettings = true;
    try {
      await this.controller.updateProject(this.settingsTarget.name, {
        flavor: this.draftFlavor,
        hostProject: this.draftHostProject,
      });
      this.settingsTarget = null;
    } catch (err) {
      this.settingsError = err instanceof Error ? err.message : String(err);
    } finally {
      this.savingSettings = false;
    }
  }
```

3. Card markup (lines 307-348): add a settings button next to the
   delete button in `.card-head` (stopPropagation like the delete
   button), and a flavor badge on the card:

```typescript
                <ui-button
                  class="card-settings"
                  variant="ghost"
                  size="sm"
                  icon="settings"
                  label=${msg('Project settings')}
                  @click=${(e: MouseEvent) => {
                    e.stopPropagation();
                    this.openSettingsModal(project);
                  }}
                ></ui-button>
```

   plus, under `.card-head`:

```typescript
              <span class="flavor">
                ${project.flavor === 'host'
                  ? msg('Host project')
                  : project.hostProject !== null
                    ? msg(str`Host: ${project.hostProject}`)
                    : msg('Plugin')}
              </span>
```

   (import `str` from `@lit/localize` — already imported in the file as
   `msgStr`; use the existing import. If the `settings` icon does not
   exist in `ui-icon`, use `icon="explorer"` or the closest existing
   glyph — check `app/ui/src/shared/components/ui-icon.ts` for the
   available names.)

4. New modal (after the delete modal, before the defaults modal):

```typescript
      <modal-dialog
        heading=${msg('Project settings')}
        ?open=${this.settingsTarget !== null}
        ?busy=${this.savingSettings}
        @modal-close=${() => this.closeSettingsModal()}
      >
        ${this.settingsTarget !== null
          ? html`
              <label class="settings-row">
                <span>${msg('Flavor')}</span>
                <ui-select
                  .options=${[
                    { value: 'plugin', label: msg('Plugin') },
                    { value: 'host', label: msg('Host') },
                  ]}
                  .value=${this.draftFlavor}
                  @change=${(e: CustomEvent) => {
                    this.draftFlavor = (e as CustomEvent<{ value: string }>).detail
                      .value as ProjectFlavor;
                  }}
                ></ui-select>
              </label>
              <label class="settings-row">
                <span>${msg('Host project')}</span>
                <ui-select
                  .options=${[
                    { value: '', label: msg('None (same project)') },
                    ...this.controller.projects
                      .filter((p) => p.name !== this.settingsTarget?.name)
                      .map((p) => ({ value: p.name, label: p.name })),
                  ]}
                  .value=${this.draftHostProject ?? ''}
                  @change=${(e: CustomEvent) => {
                    const value = (e as CustomEvent<{ value: string }>).detail.value;
                    this.draftHostProject = value === '' ? null : value;
                  }}
                ></ui-select>
              </label>
            `
          : nothing}
        ${this.settingsError === ''
          ? ''
          : html`<p class="delete-error">${this.settingsError}</p>`}
        <ui-button slot="footer" @click=${() => this.closeSettingsModal()}>
          ${msg('Cancel')}
        </ui-button>
        <ui-button
          slot="footer"
          variant="primary"
          ?loading=${this.savingSettings}
          @click=${() => void this.submitSettings()}
        >
          ${msg('Save')}
        </ui-button>
      </modal-dialog>
```

5. Styles: add `.settings-row` (flex row, gap, margin) and a muted
   `.flavor` span style next to `.date`.

6. Tests (`projects-page.test.ts`): add cases for
   - settings button opens the dialog pre-filled from the card's project;
   - save calls the controller's `updateProject` dep with the drafted flavor/host;
   - save error renders inline;
   - host-project select lists every other project and a "None" entry.

**Verify:** `bun test src/pages/projects-page.test.ts`
**Commit:** `feat(ui): add per-project flavor and host settings dialog`

### Task 8.3: import-dialog — flavor choice on creation
**File:** `app/ui/src/features/import/import-dialog.ts`
**Test:** `app/ui/src/features/import/import-dialog.test.ts` (exists — extend)
**Depends:** 7.2

1. New state (next to `@state() private name`, line 94):

```typescript
  /** Flavor for the project created by this dialog (creation mode
      only; existing projects keep their flavor). */
  @state() private flavor: ProjectFlavor = 'plugin';
```

2. In `submit()` (lines 341-400): both `startImport` calls gain
   `flavor: this.flavor` in the request object (only meaningful when
   `this.target === null`; harmless otherwise since the controller only
   uses it on creation).

3. Render: in the target/name section (`renderTarget`, line 474), when
   `this.target === null` (creation mode) render a flavor select above
   the name field:

```typescript
      <label class="field">
        <span>${msg('Project type')}</span>
        <ui-select
          .options=${[
            { value: 'plugin', label: msg('Plugin (scan versions)') },
            { value: 'host', label: msg('Host (store host surfaces)') },
          ]}
          .value=${this.flavor}
          @change=${(e: CustomEvent) => {
            this.flavor = (e as CustomEvent<{ value: string }>).detail
              .value as ProjectFlavor;
          }}
        ></ui-select>
      </label>
```

   and reset `this.flavor = 'plugin'` in `reset()` (line 127).

4. Tests (`import-dialog.test.ts`): add a case asserting the flavor
   select is rendered in creation mode and its value flows into the
   controller's `startImport` request (the test's mocked controller dep
   captures the request).

**Verify:** `bun test src/features/import/import-dialog.test.ts`
**Commit:** `feat(ui): choose project flavor when creating via import`

---

## Batch 9: Full verification (1 implementer)

### Task 9.1: Workspace green — cargo + bun + build
**Files:** none (verification only)
**Depends:** all previous tasks

From the harness-atlas repo root
(`/home/archuser/projects/home-repo/collection/project-stack-collection/stacks/tools/harness-atlas`):

```bash
cargo test                      # whole workspace (app + crates/analyzer)
cargo check                     # workspace compiles clean, no warnings
cd app/ui && bun test           # UI suite
cd app/ui && bun run build      # production frontend build
```

Acceptance checklist:
- `crates/analyzer` untouched: `git diff --stat crates/` is empty.
- No new dependencies: `git diff app/Cargo.toml app/ui/package.json` shows no added deps.
- All previously existing tests still pass (legacy same-project compat fallback, MockStore fixtures, importer pipelines).
- New behaviors covered: flavor column + backfill, designation CRUD + ON DELETE SET NULL, PATCH validation (400/404 + reasons), hosts endpoint ordering + suggestedTag, explicit hostProject override, rescan outcomes, importer column read, UI panel select + empty states, settings dialog, import flavor choice.

If anything fails, fix within the owning file's task scope and re-run
the full suite before committing.

**Commit:** only if fixes were needed: `fix(atlas): stabilize cross-project compat integration`

---

## Deviations from the design (and why)

1. **Three store ops instead of one generic update.** The design's PATCH needs to write both `flavor` and `host_project_id`; the plan adds `set_project_flavor`, `set_project_designation`, and `create_project_with_flavor` as separate `StoreOps` methods instead of one mega-op — smaller surface, each trivially testable, and `create_project(name)` keeps its signature (the ~40 existing call sites stay untouched, as decided).
2. **`suggestedTag` = highest tag.** `app/Cargo.toml` has no semver-range crate and no range-satisfaction helper exists in the codebase; adding one would violate the no-new-dependencies constraint. The hosts endpoint sorts tags with the existing `semver_sort_key` (ops.rs:105) and suggests the first one. Documented in the endpoint's doc comment.
3. **Hosts endpoint uses designation only (no legacy fallback).** The compat *check* keeps the full resolution order (explicit param → designation → same-project legacy, preserving existing tests); the *hosts metadata* endpoint reports the designation only, so a plugin project without a designation renders the UI's "designate a host project" state instead of silently listing same-project tags.
4. **Error envelope gains an optional `reason` field** (`error.rs`) rather than encoding reasons into `code`: the shared envelope's `code` stays a stable enum the frontend localizes by; `reason` carries the structured 404 sub-codes (`unknown_project`, `unknown_version`, `no_host_project`, `no_surface_for_tag`) with `skip_serializing_if` so existing payloads are byte-identical.
5. **Rescan lives in a new `app/src/api/rescan.rs`** (plus a two-line wiring task for `mod.rs`/`routes.rs`) instead of growing `projects.rs` — keeps one file per micro-task and the projects module focused on CRUD.
6. **PATCH body uses the `deserialize_some` serde pattern** so `hostProject: null` (clear) is distinguishable from an absent key (keep) — the design requires both semantics but serde's `Option<Option<T>>` alone cannot express them.
7. **`host_surfaces` keys by project NAME while `host_project_id` is an INTEGER id** (schema asymmetry confirmed in `0010_host_surfaces.sql` + `ops.rs`): id→name resolution happens in the API layer via `list_projects()`; no extra store op.
8. **Importer keeps its local `Flavor` enum** and maps from `ProjectFlavor`; the view-state `flavor` key becomes dead data with no destructive cleanup (design decision), and the legacy seeding test switches to `create_project_with_flavor`.
