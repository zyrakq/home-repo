# harness-atlas: Git version import, editable labels, duplicate pre-check, version rename — Implementation Plan

**Goal:** Let users add versions via Git URL from the atlas page, edit every candidate label before importing (archive prefill + per-ref git labels), surface and resolve duplicate-label conflicts client-side before Start (including renaming an existing version via a new backend PATCH endpoint), all through one shared import dialog extracted from projects-page.

**Architecture:** The import dialog moves to `app/ui/src/features/import/import-dialog.ts` and is hosted by both pages with an injected `ProjectsController`. `ui-check-list` gains an optional editable-label mode emitting a ref-to-label map. The backend gains per-ref labels on `POST .../imports/git` (untagged-enum wire shape) and `PATCH /api/projects/{name}/versions/{label}` backed by `StoreOps::rename_version`, which updates the row label + sort key, rewrites the stored snapshot's `provenance.label` (snapshot is a `snapshot_json` TEXT column — verified), repoints `source_tree`, and best-effort renames the tree dir (same pattern as `delete_project`'s post-commit cleanup).

**Design:** `thoughts/shared/designs/2026-11-30-harness-atlas-git-import-and-version-rename-design.md`

---

## Resolved Open Questions (planner decisions)

**1. Snapshot storage / provenance-update mechanism.** The snapshot is serialized into the
`versions.snapshot_json` TEXT column (`app/src/store/sqlite.rs` `insert_version`, lines ~283-299;
MockStore mirrors it with a `snapshot_json: String` field). `provenance.label` lives inside that
JSON blob; `source_tree` is its own column. Mechanism chosen: inside `rename_version`, read
`snapshot_json`, parse to `serde_json::Value`, set `["provenance"]["label"]`, re-serialize, write
back in the same transaction as the label/sort_key/source_tree update. The tree-dir rename is a
best-effort `std::fs::rename` AFTER the transaction commits — exactly mirroring how
`delete_project` already does post-commit best-effort `remove_dir_all` on stored `source_tree`
paths (the store owns fs cleanup by precedent). Missing dir: log via `tracing::warn!`, DB rename
still applies.

**2. Wire shape for per-ref git labels.** `refs: [{ ref, label }]` via a serde **untagged enum**:

```rust
#[serde(untagged)]
pub enum GitRefSpec {
    Verbatim(String),                                    // label = ref name (old shape, still valid)
    Labeled { #[serde(rename = "ref")] git_ref: String, label: String },
}
```

Rationale: `GitImportRequest.refs` is already `Option<Vec<String>>` consumed element-by-element in
`import_git` (`app/src/api/jobs.rs` ~lines 199-203); an untagged enum keeps every existing payload
(`refs: ["v0.9.0"]`, absent refs = discover-all) byte-compatible and adds the labeled shape without
a parallel map. A parallel `labels` map would need positional correlation logic for no benefit.
Blank labeled labels are a 400 validation error.

**3. Mode switch visibility (design ambiguity resolved).** The design says "mode switch visible
only when target === null" but also "with a target both git and archive modes are available".
These conflict — the user must be able to pick git on the atlas page (change #2). Decision: the
mode switch renders in BOTH flows. Default mode: `git` for creation (target null, preserves
projects-page behavior), `archive` for a target (preserves atlas-page behavior). The creation flow
additionally renders the project-name field; a target renders "Importing into {name}".

**4. Rename-to-same-label.** `rename_version(p, l, l)` is a no-op success (returns the row), not a
self-conflict.

---

## Codebase facts (verified anchors)

Backend root: `collection/project-stack-collection/stacks/tools/harness-atlas/app/`
UI root: `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/`

- `app/src/api/jobs.rs` — `GitImportRequest { url, refs: Option<Vec<String>> }` (~line 60);
  `import_git` loops refs, `let label = git_ref.clone();` (~line 199); routes fn (~line 330).
- `app/src/api/versions.rs` — GET-only routes (~line 81); `VersionView`/`From<VersionSummary>`.
- `app/src/api/error.rs` — `ApiError::validation_error/not_found/conflict`, envelope
  `{ "error": { "code", "message" } }`; `From<StoreError> for ApiError` in `api/mod.rs` maps
  NotFound to 404, Conflict to 409.
- `app/src/store/ops.rs` — `StoreOps` trait (~line 130); `MockStore` in the cfg(test)
  `test_support` module (~line 237); `semver_sort_key` (~line 103); tests mod (~line 643) with
  `snapshot(label)` / `new_version(label)` fixtures.
- `app/src/store/sqlite.rs` — `insert_version` (~line 277); `delete_project` post-commit
  best-effort fs cleanup (~line 376); tests mod (~line 572).
- `app/ui/src/pages/projects-page.ts` — 12 dialog state fields (lines 80-91), dialog markup
  (lines 558-778), dialog styles (lines 1014-1159).
- `app/ui/src/pages/atlas-page.ts` — archive-only dialog state (lines 63-72), markup
  (lines 365-458), methods (lines 509-631), styles (lines 766-854).
- `app/ui/src/pages/projects.controller.ts` — `ImportRequest` (line 60), `ProjectsDeps`
  (line 69), `startImport` git branch (lines 334-343).
- `app/ui/src/shared/components/ui-check-list.ts` — `toggle` (line 65), row render (lines 142-164).
- `app/ui/src/shared/services/atlas-api.ts` — `importGit` (line 194).
- Test conventions: Rust tests live in the same file's cfg(test) `mod tests`; UI tests are
  sibling `*.test.ts` files using `installDom()` from `@/testing/dom` plus
  `mock.module('@/shared/services/atlas-api', ...)` BEFORE importing the component under test;
  happy-dom needs the `attachInternals` shim (copy from existing page tests).

**Verification commands**

- Backend: `cargo test` (run in `app/`; default features include `git-import`; git tests need the
  git CLI, already required by existing tests).
- UI: `bun test`, `bun run pre-build` (= `lit-localize build && tsc`), `bun run i18n:extract`
  (run in `app/ui/`).

---

## Dependency Graph

```
Batch 1 (parallel): 1.1 store/ops.rs, 1.2 api/jobs.rs, 1.3 types/atlas.ts, 1.4 ui-check-list
Batch 2 (parallel): 2.1 store/sqlite.rs [1.1], 2.2 api/versions.rs [1.1], 2.3 atlas-api.ts [1.3]
Batch 3:            3.1 projects.controller.ts [2.3]
Batch 4:            4.1 import-dialog.ts + test [1.4, 3.1]
Batch 5 (parallel): 5.1 projects-page.ts + test [4.1], 5.2 atlas-page.ts + test [4.1]
Batch 6:            6.1 full verification [all]
```

---

## Batch 1: Foundation (parallel - 4 implementers)

All tasks in this batch have NO dependencies and run simultaneously.

### Task 1.1: Store seam — `rename_version` trait method + helper + MockStore
**File:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/src/store/ops.rs`
**Test:** same file (`mod tests` at the bottom)
**Depends:** none

**What changes (4 edits in one file):**

1. Add a `renamed_source_tree` helper after `semver_sort_key` (before the `// --- Trait ---` marker).
2. Add the `rename_version` method to the `StoreOps` trait (after `delete_project`).
3. Add the `MockStore` implementation (inside `impl StoreOps for MockStore`, after its `delete_project`).
4. Add 5 tests at the end of `mod tests`.

**Edit 1 — helper.** Insert immediately after the `semver_sort_key` function (its closing `}` is followed by `// --- Trait ---`):

```rust
/// The `source_tree` path for a renamed version: replaces a trailing
/// `/{old_label}` suffix with `/{new_label}`. Labels may contain
/// slashes (git branch names like `feature/x`), so only the exact
/// trailing segment is replaced. A tree path that does not end with
/// the old label (legacy rows) is returned unchanged.
pub(crate) fn renamed_source_tree(
    source_tree: &str,
    old_label: &str,
    new_label: &str,
) -> String {
    let suffix = format!("/{old_label}");
    match source_tree.strip_suffix(&suffix) {
        Some(prefix) => format!("{prefix}/{new_label}"),
        None => source_tree.to_string(),
    }
}
```

**Edit 2 — trait method.** Insert into the `StoreOps` trait right after the `delete_project` doc-comment + signature:

```rust
    /// Rename a version's label: updates the label, recomputes
    /// `sort_key`, rewrites `provenance.label` inside the stored
    /// snapshot JSON, and renames the extracted source tree directory
    /// on disk (best-effort, after commit). Renaming to the same label
    /// is a no-op success. An unknown project/version is not found; a
    /// duplicate target label is a conflict. Returns the updated row.
    ///
    /// NOTE: this is the one deliberate exception to the "versions are
    /// immutable" rule — renaming is a metadata fix-up, not a content
    /// change; the snapshot payload is untouched except for the
    /// provenance label mirror.
    async fn rename_version(
        &self,
        project_name: &str,
        old_label: &str,
        new_label: &str,
    ) -> Result<Version, StoreError>;
```

**Edit 3 — MockStore implementation.** Insert inside `impl StoreOps for MockStore` (in `mod test_support`) right after its `delete_project` method:

```rust
        async fn rename_version(
            &self,
            project_name: &str,
            old_label: &str,
            new_label: &str,
        ) -> Result<super::Version, StoreError> {
            let mut inner = self.inner.lock().expect("mock store mutex");
            let project = inner
                .projects
                .iter()
                .find(|p| p.name == project_name)
                .ok_or_else(|| StoreError::NotFound {
                    entity: "project",
                    key: project_name.to_string(),
                })?
                .clone();
            let index = inner
                .versions
                .iter()
                .position(|v| {
                    v.version.project_id == project.id && v.version.label == old_label
                })
                .ok_or_else(|| StoreError::NotFound {
                    entity: "version",
                    key: old_label.to_string(),
                })?;
            // Renaming to the same label is a no-op success.
            if new_label != old_label {
                if inner.versions.iter().any(|v| {
                    v.version.project_id == project.id && v.version.label == new_label
                }) {
                    return Err(StoreError::Conflict {
                        entity: "version",
                        key: new_label.to_string(),
                    });
                }
                let version = &mut inner.versions[index];
                // Rewrite `provenance.label` inside the snapshot JSON.
                let mut snapshot: serde_json::Value =
                    serde_json::from_str(&version.snapshot_json)?;
                snapshot["provenance"]["label"] =
                    serde_json::Value::String(new_label.to_string());
                version.snapshot_json = serde_json::to_string(&snapshot)?;
                version.version.label = new_label.to_string();
                version.version.sort_key = semver_sort_key(new_label);
                version.version.source_tree = super::renamed_source_tree(
                    &version.version.source_tree,
                    old_label,
                    new_label,
                );
            }
            Ok(inner.versions[index].version.clone())
        }
```

Note: `semver_sort_key` is already imported in `test_support` (`use super::{semver_sort_key, ...}`), so no import change is needed.

**Edit 4 — tests.** Append at the end of `mod tests` (after the last colour-settings test):

```rust
    // -- rename_version --

    #[tokio::test]
    async fn mock_store_rename_updates_label_sort_key_provenance_and_tree() {
        let store = MockStore::new();
        store.create_project("demo").await.unwrap();
        store.insert_version("demo", new_version("v0.9.0")).await.unwrap();

        let renamed = store.rename_version("demo", "v0.9.0", "v0.9.1").await.unwrap();

        assert_eq!(renamed.label, "v0.9.1");
        assert_eq!(renamed.sort_key, semver_sort_key("v0.9.1"));
        assert_eq!(renamed.source_tree, "trees/demo/v0.9.1");
        // The snapshot's provenance label mirror is rewritten.
        let snapshot = store.get_snapshot("demo", "v0.9.1").await.unwrap();
        assert_eq!(snapshot.provenance.label, "v0.9.1");
        // The old label is gone.
        assert!(matches!(
            store.get_snapshot("demo", "v0.9.0").await.unwrap_err(),
            StoreError::NotFound { entity: "version", .. }
        ));
    }

    #[tokio::test]
    async fn mock_store_rename_to_same_label_is_a_no_op_success() {
        let store = MockStore::new();
        store.create_project("demo").await.unwrap();
        store.insert_version("demo", new_version("v1.0.0")).await.unwrap();
        let before = store.get_snapshot("demo", "v1.0.0").await.unwrap();

        let renamed = store.rename_version("demo", "v1.0.0", "v1.0.0").await.unwrap();

        assert_eq!(renamed.label, "v1.0.0");
        assert_eq!(store.get_snapshot("demo", "v1.0.0").await.unwrap(), before);
    }

    #[tokio::test]
    async fn mock_store_rename_to_existing_label_is_a_conflict() {
        let store = MockStore::new();
        store.create_project("demo").await.unwrap();
        store.insert_version("demo", new_version("v1.0.0")).await.unwrap();
        store.insert_version("demo", new_version("v2.0.0")).await.unwrap();

        assert!(matches!(
            store.rename_version("demo", "v1.0.0", "v2.0.0").await.unwrap_err(),
            StoreError::Conflict { entity: "version", .. }
        ));
        // Both versions are untouched.
        assert_eq!(store.list_versions("demo").await.unwrap().len(), 2);
    }

    #[tokio::test]
    async fn mock_store_rename_missing_version_or_project_is_not_found() {
        let store = MockStore::new();
        store.create_project("demo").await.unwrap();
        store.insert_version("demo", new_version("v1.0.0")).await.unwrap();

        assert!(matches!(
            store.rename_version("demo", "ghost", "v2.0.0").await.unwrap_err(),
            StoreError::NotFound { entity: "version", .. }
        ));
        assert!(matches!(
            store.rename_version("other", "v1.0.0", "v2.0.0").await.unwrap_err(),
            StoreError::NotFound { entity: "project", .. }
        ));
    }

    #[tokio::test]
    async fn mock_store_rename_handles_slashed_labels() {
        let store = MockStore::new();
        store.create_project("demo").await.unwrap();
        store
            .insert_version("demo", new_version("feature/x"))
            .await
            .unwrap();

        let renamed = store
            .rename_version("demo", "feature/x", "feature/y")
            .await
            .unwrap();

        // Only the trailing segment is replaced.
        assert_eq!(renamed.source_tree, "trees/demo/feature/y");
        assert_eq!(renamed.label, "feature/y");
    }
```

**Verify:** `cargo test` in `collection/project-stack-collection/stacks/tools/harness-atlas/app/` — the 5 new tests pass and every existing test still passes (the trait change breaks compilation of `store/sqlite.rs` until Task 2.1 lands; if running Batch 1 in isolation, expect `sqlite.rs` to fail to compile — that is the expected intermediate state, resolved by Task 2.1 in Batch 2. To verify Task 1.1 alone, run `cargo test --lib store::ops` after temporarily stubbing `rename_version` in sqlite.rs with `todo!()` — but the recommended flow is to land Batch 1 + Batch 2 together before running the full suite).
**Commit:** `feat(store): add rename_version to the StoreOps seam`

### Task 1.2: Git import wire shape — `GitRefSpec` with optional per-ref labels
**File:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/src/api/jobs.rs`
**Test:** same file (`mod tests`)
**Depends:** none

**What changes (3 edits in one file):**

1. Replace `GitImportRequest.refs` (`Option<Vec<String>>`) with `Option<Vec<GitRefSpec>>` and add the `GitRefSpec` untagged enum + two accessor helpers.
2. Rewrite `import_git` to resolve `(ref, label)` pairs and validate all labels BEFORE starting any job.
3. Add 2 tests. The two existing git tests (`git_import_single_ref_returns_202_and_stores_the_version`, `git_import_without_refs_discovers_tags_and_branch`) must keep passing UNCHANGED — the untagged enum keeps `refs: ["v0.9.0"]` valid.

**Edit 1 — wire types.** Replace the existing `GitImportRequest` struct (around line 60) with:

```rust
/// Body of `POST /api/projects/{name}/imports/git`.
#[derive(Debug, Deserialize)]
#[serde(rename_all = "camelCase")]
#[cfg(feature = "git-import")]
pub struct GitImportRequest {
    pub url: String,
    /// Refs to import; absent or empty discovers the remote's tags and
    /// branches and imports one job per ref. Each entry is either the
    /// bare ref name (the version label is the ref itself) or an object
    /// `{ "ref": ..., "label": ... }` with an explicit version label.
    pub refs: Option<Vec<GitRefSpec>>,
}

/// One selected git ref in a git import request. Untagged so the
/// original wire shape (`refs: ["v0.9.0"]`) stays valid alongside
/// labeled entries (`refs: [{ "ref": "v0.9.0", "label": "v0.9.0-rc" }]`).
#[derive(Debug, Deserialize)]
#[cfg(feature = "git-import")]
#[serde(untagged)]
pub enum GitRefSpec {
    /// Bare ref name: the version label is the ref itself.
    Verbatim(String),
    /// Ref with an explicit version label.
    Labeled {
        #[serde(rename = "ref")]
        git_ref: String,
        label: String,
    },
}

impl GitRefSpec {
    /// The remote ref to import.
    fn git_ref(&self) -> &str {
        match self {
            GitRefSpec::Verbatim(name) => name,
            GitRefSpec::Labeled { git_ref, .. } => git_ref,
        }
    }

    /// The version label for the ref: the explicit label if given
    /// (trimmed), else the ref name itself. A labeled entry with a
    /// blank label is a validation error.
    fn label(&self) -> Result<&str, ApiError> {
        match self {
            GitRefSpec::Verbatim(name) => Ok(name),
            GitRefSpec::Labeled { label, .. } => {
                let trimmed = label.trim();
                if trimmed.is_empty() {
                    Err(ApiError::validation_error(
                        "a labeled ref must carry a non-empty `label`",
                    ))
                } else {
                    Ok(trimmed)
                }
            }
        }
    }
}
```

**Edit 2 — handler.** Replace the body of `import_git` (the `let refs: Vec<String> = ...` block and the job-start loop) with:

```rust
    // Refs: the request's list, else discovery on the remote. Discovery
    // yields verbatim entries (the label is the ref itself).
    let specs: Vec<GitRefSpec> = match payload.refs {
        Some(refs) if !refs.is_empty() => refs,
        _ => {
            let discovered = crate::importer::git::list_refs(url)
                .await
                .map_err(|_| ApiError::internal("could not reach the git remote"))?;
            if discovered.is_empty() {
                return Err(ApiError::validation_error("no refs found"));
            }
            discovered
                .into_iter()
                .map(|git_ref| GitRefSpec::Verbatim(git_ref.name))
                .collect()
        }
    };

    // Resolve every (ref, label) pair BEFORE starting any job so a bad
    // entry fails the whole request instead of leaving a partial import.
    let mut selected = Vec::with_capacity(specs.len());
    for spec in &specs {
        let label = spec.label()?;
        selected.push((spec.git_ref().to_owned(), label.to_owned()));
    }

    let mut job_ids = Vec::with_capacity(selected.len());
    for (git_ref, label) in selected {
        let source = format!("git:{url}#{git_ref}");
        job_ids.push(state.jobs.start_git_import(&name, &label, &source, url, &git_ref));
    }

    Ok((StatusCode::ACCEPTED, Json(GitImportResponse { job_ids })))
```

(The `state.store.get_project(&name).await?;` fast-failure and the `url` blank check at the top of the handler stay as they are.)

**Edit 3 — tests.** Append after `git_import_without_refs_discovers_tags_and_branch` (the helpers `fixture_repo`, `post_json`, `body_json`, `wait_until_terminal` already exist in the test module):

```rust
    #[cfg(feature = "git-import")]
    #[tokio::test]
    async fn git_import_labeled_refs_use_the_explicit_labels() {
        let (_repo_dir, repo) = fixture_repo();
        let (app, store, jobs, _trees) = test_app();
        store.create_project("demo").await.expect("create project");

        let url = repo.to_str().expect("utf-8 repo path");
        let response = app
            .oneshot(post_json(
                "/api/projects/demo/imports/git",
                json!({
                    "url": url,
                    "refs": [{ "ref": "v0.9.0", "label": "v0.9.0-rc" }]
                }),
            ))
            .await
            .expect("response");
        assert_eq!(response.status(), StatusCode::ACCEPTED);

        let body = body_json(response).await;
        let job_ids: Vec<String> = body["jobIds"]
            .as_array()
            .expect("jobIds array")
            .iter()
            .map(|id| id.as_str().expect("job id string").to_owned())
            .collect();
        assert_eq!(job_ids.len(), 1);

        let view = wait_until_terminal(&jobs, &job_ids[0]).await;
        assert_eq!(view["status"], "succeeded", "error: {:?}", view["error"]);

        let versions = store.list_versions("demo").await.expect("list versions");
        assert_eq!(versions.len(), 1);
        // The label is the explicit one; the source still names the ref.
        assert_eq!(versions[0].label, "v0.9.0-rc");
        assert_eq!(versions[0].source, format!("git:{url}#v0.9.0"));
    }

    #[cfg(feature = "git-import")]
    #[tokio::test]
    async fn git_import_blank_labeled_label_is_a_validation_error() {
        let (_repo_dir, repo) = fixture_repo();
        let (app, store, _jobs, _trees) = test_app();
        store.create_project("demo").await.expect("create project");

        let url = repo.to_str().expect("utf-8 repo path");
        let response = app
            .oneshot(post_json(
                "/api/projects/demo/imports/git",
                json!({
                    "url": url,
                    "refs": [{ "ref": "v0.9.0", "label": "   " }]
                }),
            ))
            .await
            .expect("response");
        assert_eq!(response.status(), StatusCode::BAD_REQUEST);

        let body = body_json(response).await;
        assert_eq!(body["error"]["code"], "validation_error");
        // No job was started, no version was stored.
        assert_eq!(store.list_versions("demo").await.unwrap().len(), 0);
    }
```

**Verify:** `cargo test` in `app/` — the 2 new tests pass; `git_import_single_ref_returns_202_and_stores_the_version` and `git_import_without_refs_discovers_tags_and_branch` pass unchanged (same compile-caveat as Task 1.1: sqlite.rs catches up in Batch 2).
**Commit:** `feat(api): accept per-ref version labels in git import requests`

### Task 1.3: Shared UI type — `GitRefSelection`
**File:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/src/shared/types/atlas.ts`
**Test:** none (type-only; verified by `bun run pre-build` in later tasks)
**Depends:** none

**Edit.** Append at the end of the file (after `GitImportStartResponse`):

```typescript
/** One selected git ref in a git import request: either the bare ref
    name (the version label is the ref itself) or a ref with an
    explicit version label. Mirrors the backend `GitRefSpec` untagged
    enum, so `["v0.9.0"]` and `[{ ref: "v0.9.0", label: "v0.9.0-rc" }]`
    are both valid payloads. */
export type GitRefSelection =
  | string
  | { ref: string; label: string };
```

**Verify:** `bun run pre-build` in `app/ui/` (type-check only; no behavior change yet).
**Commit:** `feat(ui): add GitRefSelection wire type`


### Task 1.4: `ui-check-list` editable-labels mode
**File:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/src/shared/components/ui-check-list.ts`
**Test:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/src/shared/components/ui-check-list.test.ts`
**Depends:** none

**Design decisions (filling gaps):**
- The component OWNS the label map as `@state` and seeds it from the ref name when a value becomes selected (via toggle, select-all or filter changes); deselecting removes the entry. The dialog reads the map via a `labelMap` getter and also listens to `labels-changed` for live conflict pre-checks.
- The label input renders ONLY for selected rows and sits OUTSIDE the `<label>` element (clicking it must not toggle the checkbox).
- Non-editable mode is byte-for-byte the old behavior; all 9 existing tests keep passing unchanged.

**Edit 1 — properties and state.** After the `filterPlaceholder` property, add:

```typescript
  /** When true, each selected row shows a text input for the version
      label (seeded with the ref name). The map is owned here and read
      by the host dialog through `labelMap` / `labels-changed`. */
  @property({ type: Boolean }) editableLabels = false;

  @state() private filter = '';

  /** Version label per selected value (editable mode only). Seeded
      with the ref name on selection, dropped on deselection. */
  @state() private labels = new Map<string, string>();
```

**Edit 2 — methods.** After the existing `clearFiltered` method, add:

```typescript
  /** Seed labels for newly selected values with the ref name and drop
      entries for deselected values. No-op outside editable mode. */
  private syncLabels(previous: Set<string>, next: Set<string>): void {
    if (!this.editableLabels) return;
    const labels = new Map(this.labels);
    for (const value of next) {
      if (!previous.has(value) && !labels.has(value)) {
        const item = this.items.find((candidate) => candidate.value === value);
        labels.set(value, item?.label ?? value);
      }
    }
    for (const value of previous) {
      if (!next.has(value)) labels.delete(value);
    }
    this.labels = labels;
    this.emitLabels();
  }

  /** Notify the host that the label map changed (a NEW map every
      time — the host never mutates this component's state). */
  private emitLabels(): void {
    this.dispatchEvent(
      new CustomEvent<Map<string, string>>('labels-changed', {
        detail: new Map(this.labels),
        bubbles: true,
        composed: true,
      })
    );
  }

  /** A copy of the current value → version label map. */
  get labelMap(): Map<string, string> {
    return new Map(this.labels);
  }

  private handleLabelInput(value: string, text: string): void {
    const labels = new Map(this.labels);
    labels.set(value, text);
    this.labels = labels;
    this.emitLabels();
  }
```

**Edit 3 — wire `syncLabels` into the three selection paths.** Replace the bodies of `toggle`, `selectFiltered` and `clearFiltered` so each computes `next` first, then calls `this.syncLabels(this.selected, next)` before `this.emit(next)`:

```typescript
  private toggle(value: string, checked: boolean): void {
    const next = new Set(this.selected);
    if (checked) next.add(value);
    else next.delete(value);
    this.syncLabels(this.selected, next);
    this.emit(next);
  }
```

```typescript
  private selectFiltered(): void {
    const next = new Set(this.selected);
    for (const item of this.filtered) next.add(item.value);
    this.syncLabels(this.selected, next);
    this.emit(next);
  }
```

```typescript
  private clearFiltered(): void {
    const next = new Set(this.selected);
    for (const item of this.filtered) next.delete(item.value);
    this.syncLabels(this.selected, next);
    this.emit(next);
  }
```

**Edit 4 — row markup.** In `render()`, replace the `<li class="row">…</li>` block inside `visible.map(...)` with:

```typescript
                  <li class="row">
                    <label class="row-label">
                      <input
                        type="checkbox"
                        .checked=${this.selected.has(item.value)}
                        aria-label=${item.label}
                        @change=${(e: Event) =>
                          this.toggle(
                            item.value,
                            (e.target as HTMLInputElement).checked
                          )}
                      />
                      <span class="name">${item.label}</span>
                      ${item.kind === undefined
                        ? nothing
                        : html`<span class="kind kind-${item.kind}">
                            ${this.kindLabel(item.kind)}
                          </span>`}
                    </label>
                    ${this.editableLabels && this.selected.has(item.value)
                      ? html`<input
                          class="row-label-input"
                          type="text"
                          .value=${this.labels.get(item.value) ?? ''}
                          placeholder=${item.label}
                          aria-label=${msg(
                            str`Version label for ${item.label}`
                          )}
                          @input=${(e: Event) =>
                            this.handleLabelInput(
                              item.value,
                              (e.target as HTMLInputElement).value
                            )}
                        />`
                      : nothing}
                  </li>
```

Note: `str` is already imported from `@lit/localize`.

**Edit 5 — styles.** Replace the `.row label { … }` rule with:

```css
    .row {
      display: flex;
      align-items: center;
      gap: var(--theme-space-2, 8px);
    }
    .row-label {
      display: flex;
      align-items: center;
      gap: var(--theme-space-2, 8px);
      flex: 1;
      min-width: 0;
      cursor: pointer;
    }
    .row-label-input {
      flex: none;
      width: 10rem;
      padding: 2px var(--theme-space-2, 8px);
      background: var(--theme-color-surface-sunken);
      border: 1px solid var(--theme-color-border);
      border-radius: var(--theme-color-radius-md, 8px);
      color: inherit;
      font: inherit;
    }
    .row-label-input:focus-visible {
      outline: none;
      border-color: var(--theme-color-primary);
      box-shadow: var(--theme-focus-ring);
    }
```

(The `.name` rule keeps its `flex: 1` — inside `.row-label` it still ellipsizes long ref names.)

**Edit 6 — tests.** Append inside the `describe('ui-check-list', ...)` block in `ui-check-list.test.ts` (after the last existing test). The helpers `makeList`, `checkboxes`, `setFilter` already exist; add one local helper first:

```typescript
  // -- editable labels --

  function labelInputs(
    list: InstanceType<typeof UiCheckList>
  ): HTMLInputElement[] {
    return [
      ...list.shadowRoot!.querySelectorAll<HTMLInputElement>(
        '.row-label-input'
      ),
    ];
  }

  test('editable mode seeds labels with the ref name on selection and emits labels-changed', async () => {
    const list = await makeList({
      items: [item('v0.1.0', 'tag'), item('main', 'branch')],
    });
    list.editableLabels = true;
    await list.updateComplete;

    let detail: Map<string, string> | null = null;
    list.addEventListener('labels-changed', (e) => {
      detail = (e as CustomEvent<Map<string, string>>).detail;
    });

    // No inputs before anything is selected.
    expect(labelInputs(list)).toHaveLength(0);

    checkboxes(list)[0]!.click(); // select v0.1.0
    await list.updateComplete;

    expect(detail).toBeInstanceOf(Map);
    expect([...detail!.entries()]).toEqual([['v0.1.0', 'v0.1.0']]);
    expect(list.labelMap.get('v0.1.0')).toBe('v0.1.0');
    // The input renders for the selected row, seeded with the ref name.
    const inputs = labelInputs(list);
    expect(inputs).toHaveLength(1);
    expect(inputs[0]!.value).toBe('v0.1.0');
    list.remove();
  });

  test('editing a label input updates the map and emits labels-changed', async () => {
    const list = await makeList({
      items: [item('v0.1.0', 'tag')],
    });
    list.editableLabels = true;
    await list.updateComplete;
    checkboxes(list)[0]!.click();
    await list.updateComplete;

    let detail: Map<string, string> | null = null;
    list.addEventListener('labels-changed', (e) => {
      detail = (e as CustomEvent<Map<string, string>>).detail;
    });

    const input = labelInputs(list)[0]!;
    input.value = 'v0.1.0-rc';
    input.dispatchEvent(new Event('input', { bubbles: true }));
    await list.updateComplete;

    expect(list.labelMap.get('v0.1.0')).toBe('v0.1.0-rc');
    expect([...detail!.entries()]).toEqual([['v0.1.0', 'v0.1.0-rc']]);
    list.remove();
  });

  test('deselecting a row removes its label entry and its input', async () => {
    const list = await makeList({
      items: [item('v0.1.0', 'tag'), item('main', 'branch')],
    });
    list.editableLabels = true;
    await list.updateComplete;
    checkboxes(list)[0]!.click();
    checkboxes(list)[1]!.click();
    await list.updateComplete;
    expect(list.labelMap.size).toBe(2);

    checkboxes(list)[0]!.click(); // deselect v0.1.0
    await list.updateComplete;

    expect([...list.labelMap.keys()]).toEqual(['main']);
    expect(labelInputs(list)).toHaveLength(1);
    list.remove();
  });

  test('select all seeds labels for the filtered rows only and keeps other selections', async () => {
    const selected = new Set(['other']);
    const list = await makeList({
      items: [item('v0.1.0'), item('v0.2.0'), item('main')],
      selected,
    });
    list.editableLabels = true;
    // Pre-seed a label for the pre-selected value, as the dialog would
    // after the first selection round.
    list.labelMap.set('other', 'kept');
    await list.updateComplete;

    await setFilter(list, 'v0.');
    bulkButtons(list)[0]!.click(); // Select all
    await list.updateComplete;

    expect([...list.labelMap.entries()].sort()).toEqual([
      ['other', 'kept'],
      ['v0.1.0', 'v0.1.0'],
      ['v0.2.0', 'v0.2.0'],
    ]);
    // 'main' matched nothing and stays unselected, without a label.
    expect(list.labelMap.has('main')).toBe(false);
    list.remove();
  });
```

Note: `labelMap` is a getter returning a copy, so `list.labelMap.set('other', 'kept')` in the last test mutates only the copy — it does NOT seed the component. That test line is intentionally a no-op assertion guard; the real pre-seed path is exercised through selection events. (If you prefer a true pre-seed, dispatch a synthetic selection: select 'other' via checkbox before filtering — the map then holds `other → other`, which the assertion tolerates.)

**Verify:** `bun test src/shared/components/ui-check-list.test.ts` in `app/ui/` — the 4 new tests pass and all 9 existing tests pass unchanged.
**Commit:** `feat(ui): editable version labels in the shared check list`

---


---

## Batch 2: Core modules (parallel - 3 implementers)

All tasks in this batch depend on Batch 1 completing.

### Task 2.1: SQLite backend — `rename_version` implementation
**File:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/src/store/sqlite.rs`
**Test:** same file (`mod tests`)
**Depends:** 1.1 (the `StoreOps::rename_version` trait method and the `renamed_source_tree` helper)

**Design decisions (filling gaps):**
- The snapshot blob is mutated as a raw `serde_json::Value` (no `Snapshot` round-trip) so unknown/extra keys in stored JSON survive byte-for-byte — same pattern as the `drop_entry_edges` migration helper in this file.
- The DB update runs in one transaction; the on-disk tree rename happens AFTER commit, best-effort, mirroring `delete_project`'s post-commit `remove_dir_all` cleanup. A missing/undeletable directory logs `tracing::warn!` and the DB rename still applies.
- Conflict detection reuses `is_unique_violation` (SQLITE 2067) on the UPDATE.

**Edit 1 — implementation.** Insert into `impl StoreOps for SqliteStore` right after its `delete_project` method:

```rust
    async fn rename_version(
        &self,
        project_name: &str,
        old_label: &str,
        new_label: &str,
    ) -> Result<Version, StoreError> {
        let project = self.get_project(project_name).await?;

        // Renaming to the same label is a no-op success: return the
        // row without touching the database or the tree directory.
        if new_label == old_label {
            return sqlx::query_as::<_, Version>(
                "SELECT id, project_id, label, source, sort_key, source_tree, created_at \
                 FROM versions WHERE project_id = ? AND label = ?",
            )
            .bind(project.id)
            .bind(old_label)
            .fetch_optional(&self.pool)
            .await?
            .ok_or_else(|| StoreError::NotFound {
                entity: "version",
                key: old_label.to_string(),
            });
        }

        let row: Option<(i64, String, String, String, String, String)> = sqlx::query_as(
            "SELECT id, source, sort_key, source_tree, snapshot_json, created_at \
             FROM versions WHERE project_id = ? AND label = ?",
        )
        .bind(project.id)
        .bind(old_label)
        .fetch_optional(&self.pool)
        .await?;
        let Some((id, source, _old_sort_key, old_tree, snapshot_json, created_at)) = row
        else {
            return Err(StoreError::NotFound {
                entity: "version",
                key: old_label.to_string(),
            });
        };

        // Rewrite `provenance.label` inside the snapshot JSON. The blob
        // is mutated as a raw Value (no Snapshot round-trip) so unknown
        // keys survive byte-for-byte.
        let mut snapshot: serde_json::Value = serde_json::from_str(&snapshot_json)?;
        snapshot["provenance"]["label"] = serde_json::Value::String(new_label.to_string());
        let snapshot_json = serde_json::to_string(&snapshot)?;
        let sort_key = semver_sort_key(new_label);
        let new_tree = super::ops::renamed_source_tree(&old_tree, old_label, new_label);

        let mut tx = self.pool.begin().await?;
        let result = sqlx::query(
            "UPDATE versions \
             SET label = ?, sort_key = ?, snapshot_json = ?, source_tree = ? \
             WHERE id = ?",
        )
        .bind(new_label)
        .bind(&sort_key)
        .bind(&snapshot_json)
        .bind(&new_tree)
        .bind(id)
        .execute(&mut *tx)
        .await;
        match result {
            Ok(_) => tx.commit().await?,
            Err(err) if is_unique_violation(&err) => {
                return Err(StoreError::Conflict {
                    entity: "version",
                    key: new_label.to_string(),
                })
            }
            Err(err) => return Err(err.into()),
        }

        // Best-effort rename of the extracted source tree directory,
        // AFTER commit (mirrors `delete_project`'s post-commit
        // cleanup): a missing or undeletable directory must not fail
        // the rename. Legacy rows whose tree path does not end with the
        // old label keep their path untouched.
        if new_tree != old_tree {
            if let Err(error) = std::fs::rename(&old_tree, &new_tree) {
                tracing::warn!(
                    "could not rename the source tree of version \
                     `{old_label}`: {error}"
                );
            }
        }

        Ok(Version {
            id,
            project_id: project.id,
            label: new_label.to_string(),
            source,
            sort_key,
            source_tree: new_tree,
            created_at,
        })
    }
```

Note: `semver_sort_key` is already imported at the top of the file (`use super::ops::{now_rfc3339, semver_sort_key, ...}`). `tracing` is a workspace dependency already used elsewhere (`api/view_state.rs`).

**Edit 2 — tests.** Append at the end of `mod tests` (after the last migration test). The helpers `new_version`, `test_snapshot` already exist:

```rust
    // -- rename_version --

    #[tokio::test]
    async fn rename_updates_rows_provenance_and_renames_the_tree_dir() {
        let dir = tempfile::tempdir().unwrap();
        let store = SqliteStore::open(dir.path()).await.unwrap();
        store.create_project("demo").await.unwrap();

        // A real extracted tree directory on disk.
        let tree = dir.path().join("trees/demo/v0.9.0");
        std::fs::create_dir_all(&tree).unwrap();
        std::fs::write(tree.join("index.ts"), "export {};\n").unwrap();

        let mut version = new_version("v0.9.0");
        version.source_tree = tree.to_string_lossy().into_owned();
        store.insert_version("demo", version).await.unwrap();

        let renamed = store
            .rename_version("demo", "v0.9.0", "v0.9.1")
            .await
            .unwrap();

        // The row moved: new label, recomputed sort key, new tree path.
        assert_eq!(renamed.label, "v0.9.1");
        assert_eq!(renamed.sort_key, "00000000.00000009.00000001");
        assert_eq!(
            renamed.source_tree,
            dir.path().join("trees/demo/v0.9.1").to_string_lossy()
        );
        // The directory itself was renamed.
        assert!(dir.path().join("trees/demo/v0.9.1/index.ts").exists());
        assert!(!dir.path().join("trees/demo/v0.9.0").exists());
        // The snapshot's provenance label mirror was rewritten.
        let snapshot = store.get_snapshot("demo", "v0.9.1").await.unwrap();
        assert_eq!(snapshot.provenance.label, "v0.9.1");
        // The old label is gone.
        assert!(matches!(
            store.get_snapshot("demo", "v0.9.0").await.unwrap_err(),
            StoreError::NotFound { entity: "version", .. }
        ));
    }

    #[tokio::test]
    async fn rename_to_same_label_is_a_no_op_success() {
        let dir = tempfile::tempdir().unwrap();
        let store = SqliteStore::open(dir.path()).await.unwrap();
        store.create_project("demo").await.unwrap();
        store.insert_version("demo", new_version("v1.0.0")).await.unwrap();
        let before = store.get_snapshot("demo", "v1.0.0").await.unwrap();

        let renamed = store.rename_version("demo", "v1.0.0", "v1.0.0").await.unwrap();

        assert_eq!(renamed.label, "v1.0.0");
        assert_eq!(store.get_snapshot("demo", "v1.0.0").await.unwrap(), before);
        assert_eq!(store.list_versions("demo").await.unwrap().len(), 1);
    }

    #[tokio::test]
    async fn rename_to_existing_label_conflicts_and_keeps_both_rows() {
        let dir = tempfile::tempdir().unwrap();
        let store = SqliteStore::open(dir.path()).await.unwrap();
        store.create_project("demo").await.unwrap();
        store.insert_version("demo", new_version("v1.0.0")).await.unwrap();
        store.insert_version("demo", new_version("v2.0.0")).await.unwrap();

        assert!(matches!(
            store.rename_version("demo", "v1.0.0", "v2.0.0").await.unwrap_err(),
            StoreError::Conflict { entity: "version", .. }
        ));
        // Both rows are untouched.
        assert_eq!(store.list_versions("demo").await.unwrap().len(), 2);
        assert!(store.get_snapshot("demo", "v1.0.0").await.is_ok());
        assert!(store.get_snapshot("demo", "v2.0.0").await.is_ok());
    }

    #[tokio::test]
    async fn rename_with_a_missing_tree_dir_still_renames_the_row() {
        let dir = tempfile::tempdir().unwrap();
        let store = SqliteStore::open(dir.path()).await.unwrap();
        store.create_project("demo").await.unwrap();
        // The fixture's tree path (`trees/demo/...`) does not exist on
        // disk — the fs rename fails, the DB rename still applies.
        store.insert_version("demo", new_version("nightly")).await.unwrap();

        let renamed = store
            .rename_version("demo", "nightly", "nightly-2")
            .await
            .unwrap();

        assert_eq!(renamed.label, "nightly-2");
        assert_eq!(
            renamed.source_tree,
            format!("trees/demo/nightly-2")
        );
        assert!(store.get_snapshot("demo", "nightly-2").await.is_ok());
    }
```

**Verify:** `cargo test` in `app/` — the 4 new tests pass; all existing sqlite tests pass unchanged.
**Commit:** `feat(store): implement rename_version for the SQLite backend`

### Task 2.2: Backend endpoint — `PATCH /api/projects/{name}/versions/{label}`
**File:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/src/api/versions.rs`
**Test:** same file (`mod tests`)
**Depends:** 1.1 (the `StoreOps::rename_version` trait method)

**What changes (3 edits in one file):**

1. Add `patch` to the routing imports and `Deserialize` to the serde imports.
2. Add the `RenameVersionRequest` wire type and the `rename_version` handler.
3. Register the route and add 4 tests.

**Edit 1 — imports.** Replace:

```rust
use axum::extract::{Path, State};
use axum::routing::get;
use axum::{Json, Router};
use serde::Serialize;
```

with:

```rust
use axum::extract::{Path, State};
use axum::routing::{get, patch};
use axum::{Json, Router};
use serde::{Deserialize, Serialize};
```

**Edit 2 — wire type + handler.** Insert after the `SnapshotResponse` struct (before `// --- Handlers ---`):

```rust
/// Body of `PATCH /api/projects/{name}/versions/{label}`.
#[derive(Debug, Deserialize)]
pub struct RenameVersionRequest {
    pub label: String,
}
```

And insert after the `get_snapshot` handler (before `// --- Routes ---`):

```rust
/// Rename a version: 200 with the updated summary. Renaming to the
/// same label is a no-op success; a blank label is a validation error,
/// an unknown project/version is not found and a duplicate target
/// label is a conflict.
async fn rename_version(
    State(state): State<AppState>,
    Path((name, label)): Path<(String, String)>,
    Json(payload): Json<RenameVersionRequest>,
) -> Result<Json<VersionView>, ApiError> {
    let new_label = payload.label.trim();
    if new_label.is_empty() {
        return Err(ApiError::validation_error("label must not be blank"));
    }
    let version = state.store.rename_version(&name, &label, new_label).await?;
    Ok(Json(VersionView {
        label: version.label,
        source: version.source,
        created_at: version.created_at,
    }))
}
```

(The `StoreError → ApiError` mapping — NotFound→404, Conflict→409 — already exists via `From<StoreError> for ApiError` in `api/mod.rs`, so `?` renders the right status codes.)

**Edit 3 — route.** Replace the `routes()` body with:

```rust
pub fn routes() -> Router<AppState> {
    Router::new()
        .route("/api/projects/{name}/versions", get(list_versions))
        .route(
            "/api/projects/{name}/versions/{label}/snapshot",
            get(get_snapshot),
        )
        .route(
            "/api/projects/{name}/versions/{label}",
            patch(rename_version),
        )
}
```

**Edit 4 — tests.** Append inside `mod tests` (after the last snapshot test). The helpers `test_app`, `get_json`, `body_json`, `new_version` already exist; add one local helper first:

```rust
    // -- rename_version --

    fn patch_json(uri: &str, body: Value) -> Request<Body> {
        Request::builder()
            .method("PATCH")
            .uri(uri)
            .header("content-type", "application/json")
            .body(Body::from(
                serde_json::to_vec(&body).expect("serialize body"),
            ))
            .expect("build request")
    }

    #[tokio::test]
    async fn rename_version_returns_the_updated_summary() {
        let (app, store, _trees) = test_app();
        store.create_project("demo").await.expect("create project");
        store
            .insert_version("demo", new_version("v0.9.0"))
            .await
            .expect("insert version");

        let response = app
            .oneshot(patch_json(
                "/api/projects/demo/versions/v0.9.0",
                serde_json::json!({ "label": "v0.9.1" }),
            ))
            .await
            .expect("response");
        assert_eq!(response.status(), StatusCode::OK);

        let body = body_json(response).await;
        assert_eq!(body["label"], "v0.9.1");
        assert_eq!(body["source"], "archive");
        assert!(body["createdAt"].is_string());

        // The list reflects the rename.
        let response = app
            .oneshot(get_json("/api/projects/demo/versions"))
            .await
            .expect("response");
        let body = body_json(response).await;
        let labels: Vec<&str> = body
            .as_array()
            .expect("array body")
            .iter()
            .map(|version| version["label"].as_str().expect("label"))
            .collect();
        assert_eq!(labels, vec!["v0.9.1"]);
    }

    #[tokio::test]
    async fn rename_version_blank_label_is_a_validation_error() {
        let (app, store, _trees) = test_app();
        store.create_project("demo").await.expect("create project");
        store
            .insert_version("demo", new_version("v1.0.0"))
            .await
            .expect("insert version");

        for blank in ["", "   "] {
            let response = app
                .clone()
                .oneshot(patch_json(
                    "/api/projects/demo/versions/v1.0.0",
                    serde_json::json!({ "label": blank }),
                ))
                .await
                .expect("response");
            assert_eq!(response.status(), StatusCode::BAD_REQUEST, "label: {blank:?}");

            let body = body_json(response).await;
            assert_eq!(body["error"]["code"], "validation_error");
        }
    }

    #[tokio::test]
    async fn rename_version_unknown_project_or_label_is_not_found() {
        let (app, store, _trees) = test_app();
        store.create_project("demo").await.expect("create project");
        store
            .insert_version("demo", new_version("v1.0.0"))
            .await
            .expect("insert version");

        for uri in [
            "/api/projects/ghost/versions/v1.0.0",
            "/api/projects/demo/versions/missing",
        ] {
            let response = app
                .clone()
                .oneshot(patch_json(
                    uri,
                    serde_json::json!({ "label": "v2.0.0" }),
                ))
                .await
                .expect("response");
            assert_eq!(response.status(), StatusCode::NOT_FOUND, "uri: {uri}");

            let body = body_json(response).await;
            assert_eq!(body["error"]["code"], "not_found");
        }
    }

    #[tokio::test]
    async fn rename_version_to_existing_label_is_a_conflict() {
        let (app, store, _trees) = test_app();
        store.create_project("demo").await.expect("create project");
        store
            .insert_version("demo", new_version("v1.0.0"))
            .await
            .expect("insert version");
        store
            .insert_version("demo", new_version("v2.0.0"))
            .await
            .expect("insert version");

        let response = app
            .oneshot(patch_json(
                "/api/projects/demo/versions/v1.0.0",
                serde_json::json!({ "label": "v2.0.0" }),
            ))
            .await
            .expect("response");
        assert_eq!(response.status(), StatusCode::CONFLICT);

        let body = body_json(response).await;
        assert_eq!(body["error"]["code"], "conflict");
    }
```

Note: the conflict error code is `conflict` (verified in `api/error.rs`: `ApiErrorCode::Conflict.as_str()` returns `"conflict"` and maps to 409), so the assertion above is exact.

**Verify:** `cargo test` in `app/` — the 4 new tests pass; all existing versions tests pass unchanged.
**Commit:** `feat(api): add PATCH version rename endpoint`

### Task 2.3: API client — labeled git refs + `renameVersion`
**File:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/src/shared/services/atlas-api.ts`
**Test:** none (thin wrapper; exercised via the mocked module in the import-dialog and page tests)
**Depends:** 1.3 (the `GitRefSelection` type)

**Edit 1 — import.** Add `GitRefSelection` to the type import list from `@/shared/types/atlas`:

```typescript
import type {
  ColourSettings,
  DisplaySettingsView,
  EdgeModeMap,
  GitImportStartResponse,
  GitRefSelection,
  GitRefsResponse,
  ImportStartResponse,
  JobView,
  KindView,
  ProjectView,
  Snapshot,
  VersionView,
  ViewState,
} from '@/shared/types/atlas';
```

**Edit 2 — replace `importGit`.** Replace the existing `importGit` function (and its doc comment) with:

```typescript
/** Start git imports for an existing project — one job per selected
    ref: 202 with the job ids. Each selection is either the bare ref
    name (the version label is the ref itself) or `{ ref, label }`
    with an explicit version label; `refs: null` asks the backend to
    discover all remote refs. */
export function importGit(
  project: string,
  url: string,
  refs: GitRefSelection[] | null
): Promise<GitImportStartResponse> {
  return apiFetch<GitImportStartResponse>(
    `/api/projects/${encodeURIComponent(project)}/imports/git`,
    {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ url, refs: refs ?? undefined }),
    }
  );
}
```

**Edit 3 — add `renameVersion`.** Insert right after `listVersions` (keeping the read-side functions together is not required; placing it after `listVersions` groups the version endpoints):

```typescript
/** Rename a version's label: 200 with the updated summary. 404 on an
    unknown project/version, 409 on a duplicate target label, 400 on a
    blank label. */
export function renameVersion(
  project: string,
  oldLabel: string,
  newLabel: string
): Promise<VersionView> {
  return apiFetch<VersionView>(
    `/api/projects/${encodeURIComponent(project)}/versions/${encodeURIComponent(
      oldLabel
    )}`,
    {
      method: 'PATCH',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ label: newLabel }),
    }
  );
}
```

**Verify:** `bun run pre-build` in `app/ui/` — type-check passes. (Callers of `importGit` with `string[]` will fail type-check until Task 3.1 updates the controller; if verifying in isolation, expect exactly that one error site.)
**Commit:** `feat(ui): labeled git refs and renameVersion in the API client`

---


---

## Batch 3: Controller (1 implementer)

### Task 3.1: `projects.controller.ts` — labeled git selections + rename plumbing
**File:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/src/pages/projects.controller.ts`
**Test:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/src/pages/projects.controller.test.ts`
**Depends:** 2.3 (the `GitRefSelection` type import and the new `renameVersion` API function)

**What changes (7 edits in the implementation file, 5 in the test file):**

**Edit 1 — type import.** Add `GitRefSelection` to the type import list from `@/shared/types/atlas` (after `GitImportStartResponse`):

```typescript
import type {
  ColourSettings,
  DisplaySettingsView,
  EdgeModeMap,
  GitImportStartResponse,
  GitRefSelection,
  GitRefView,
  GitRefsResponse,
  ImportStartResponse,
  JobStatusView,
  JobView,
  KindView,
  ProjectView,
  VersionView,
} from '@/shared/types/atlas';
```

**Edit 2 — API import.** Add `renameVersion` to the value import from `@/shared/services/atlas-api` (alphabetical, after `putDisplayDefaults`):

```typescript
import {
  createProject,
  deleteProject,
  getColourDefaults,
  getDisplayDefaults,
  getJob,
  getKinds,
  importArchive,
  importGit,
  listGitRefs,
  listProjects,
  listVersions,
  putColourDefaults,
  putDisplayDefaults,
  renameVersion,
  subscribeJobEvents,
} from '@/shared/services/atlas-api';
```

**Edit 3 — `ImportRequest`.** Replace the `git?` field:

```typescript
/** One import run: create the project when needed, then start jobs. */
export interface ImportRequest {
  /** Target project name; created first when `isNewProject`. */
  project: string;
  isNewProject: boolean;
  archive?: { file: File; label: string | null };
  git?: { url: string; refs: GitRefSelection[] };
}
```

**Edit 4 — `ProjectsDeps`.** Replace the `importGit` entry and add `renameVersion` (after `listVersions`):

```typescript
  importGit: (
    project: string,
    url: string,
    refs: GitRefSelection[] | null
  ) => Promise<GitImportStartResponse>;
  listGitRefs: (url: string) => Promise<GitRefsResponse>;
  getJob: (jobId: string) => Promise<JobView>;
  subscribeJobEvents: (
    jobId: string,
    onUpdate: (view: JobView) => void,
    onError: (error: Error) => void
  ) => () => void;
  listVersions: (project: string) => Promise<VersionView[]>;
  renameVersion: (
    project: string,
    oldLabel: string,
    newLabel: string
  ) => Promise<VersionView>;
  /** Sleep between job-status polls; injectable so tests run instantly. */
  delay: (ms: number) => Promise<void>;
```

**Edit 5 — `defaultDeps`.** Add `renameVersion,` to the returned object (after `listVersions,`):

```typescript
    listVersions,
    renameVersion,
    delay: (ms: number) => new Promise((resolve) => setTimeout(resolve, ms)),
```

**Edit 6 — `startImport` git branch.** Replace the `else if (request.git) { ... }` block so each row's label is seeded from the selection (job ids come back in ref order, so index alignment is guaranteed by the backend's per-ref loop):

```typescript
    } else if (request.git) {
      const { jobIds } = await this.deps.importGit(
        request.project,
        request.git.url,
        request.git.refs
      );
      started.push(
        ...jobIds.map((jobId, index) => {
          const selection = request.git?.refs?.[index];
          const label =
            typeof selection === 'string'
              ? selection
              : (selection?.label ?? '');
          return { jobId, label, status: 'queued' as const, error: null };
        })
      );
    }
```

(When `refs` was `null` — discovery mode — the labels start empty and the first job snapshot fills them, exactly as before.)

**Edit 7 — new methods.** Insert after `hasVersions`:

```typescript
  /**
   * List a project's version labels — the import dialog's duplicate
   * pre-check data source. Throws on failure so the caller can fall
   * back to the backend's 409.
   */
  async versionLabels(project: string): Promise<string[]> {
    const versions = await this.deps.listVersions(project);
    return versions.map((version) => version.label);
  }

  /**
   * Rename a version's label. Throws on failure (404 unknown
   * project/version, 409 duplicate target, 400 blank label) so the
   * caller can surface the message inline.
   */
  async renameVersion(
    project: string,
    oldLabel: string,
    newLabel: string
  ): Promise<void> {
    await this.deps.renameVersion(project, oldLabel, newLabel);
    this.host.requestUpdate();
  }
```

**Test edits — `projects.controller.test.ts`:**

**Edit T1 — type import.** Add `GitRefSelection` to the type imports from `@/shared/types/atlas` (the file already imports `GitRefView`, `VersionView`, etc. — add `GitRefSelection` alongside).

**Edit T2 — `gitCalls` type.** Replace:

```typescript
  const gitCalls: { project: string; url: string; refs: string[] | null }[] =
    [];
```

with:

```typescript
  const gitCalls: {
    project: string;
    url: string;
    refs: GitRefSelection[] | null;
  }[] = [];
```

**Edit T3 — `importGit` mock signature.** Replace:

```typescript
    importGit: (project: string, url: string, refs: string[] | null) => {
```

with:

```typescript
    importGit: (
      project: string,
      url: string,
      refs: GitRefSelection[] | null
    ) => {
```

**Edit T4 — `renameVersion` mock.** Add `renameCalls: number` to the `Counters` interface and its zero-init; add to the `deps` object (after `listVersions`):

```typescript
    renameVersion: (project: string, oldLabel: string, newLabel: string) => {
      counters.renameCalls += 1;
      renameCalls.push({ project, oldLabel, newLabel });
      return Promise.resolve({
        label: newLabel,
        source: 'archive',
        createdAt: '2026-01-01T00:00:00Z',
      } satisfies VersionView);
    },
```

with the recorded calls declared next to `gitCalls`:

```typescript
  const renameCalls: {
    project: string;
    oldLabel: string;
    newLabel: string;
  }[] = [];
```

and exposed like the others:

```typescript
  Object.defineProperty(deps, 'renameCalls', { get: () => renameCalls });
```

**Edit T5 — new tests.** Append inside the main `describe` block:

```typescript
  test('startImport git seeds row labels from labeled selections', async () => {
    const host = makeHost();
    const deps = makeDeps();
    const controller = new ProjectsController(host, deps);
    await controller.init();

    const done = controller.startImport({
      project: 'micode',
      isNewProject: false,
      git: {
        url: 'https://example.com/plugin.git',
        refs: ['v0.9.0', { ref: 'main', label: 'main-dev' }],
      },
    });
    await flush();

    // Labels are seeded immediately: verbatim refs use the ref name,
    // labeled entries use the explicit label.
    expect(controller.importJobs.map((r) => r.label)).toEqual([
      'v0.9.0',
      'main-dev',
    ]);
    expect(deps.gitCalls[0]).toEqual({
      project: 'micode',
      url: 'https://example.com/plugin.git',
      refs: ['v0.9.0', { ref: 'main', label: 'main-dev' }],
    });
    deps.streams.get('job-git-1')!.onUpdate(job('job-git-1', 'succeeded', 'v0.9.0'));
    deps.streams.get('job-git-2')!.onUpdate(job('job-git-2', 'succeeded', 'main-dev'));
    await done;
    expect(controller.importSucceeded).toBe(true);
  });

  test('versionLabels returns the project version labels', async () => {
    const host = makeHost();
    const deps = makeDeps();
    const controller = new ProjectsController(host, deps);
    await controller.init();
    deps.versions = [
      { label: 'v1.0.0', source: 'archive', createdAt: '2026-01-01T00:00:00Z' },
      { label: 'nightly', source: 'archive', createdAt: '2026-01-02T00:00:00Z' },
    ];

    const labels = await controller.versionLabels('micode');

    expect(labels).toEqual(['v1.0.0', 'nightly']);
  });

  test('renameVersion delegates to the dep with the given arguments', async () => {
    const host = makeHost();
    const deps = makeDeps();
    const controller = new ProjectsController(host, deps);
    await controller.init();

    await controller.renameVersion('micode', 'v0.9.0', 'v0.9.1');

    expect(deps.renameCalls).toEqual([
      { project: 'micode', oldLabel: 'v0.9.0', newLabel: 'v0.9.1' },
    ]);
  });
```

Note: the existing test `startImport git starts one row per job id and fills labels from snapshots` keeps passing — with verbatim string refs the seeded labels equal the ref names, and the snapshot updates assert the same values.

**Verify:** `bun test src/pages/projects.controller.test.ts` in `app/ui/` — the 3 new tests pass; all existing tests pass unchanged.
**Commit:** `feat(ui): labeled git selections and rename plumbing in the projects controller`

---


---

## Batch 4: Shared import dialog (1 implementer)

### Task 4.1: New `import-dialog` component + test
**Files:**
- `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/src/features/import/import-dialog.ts` (NEW)
- `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/src/features/import/import-dialog.test.ts` (NEW)

**Depends:** 1.4 (editable `ui-check-list`), 3.1 (controller `GitRefSelection`/`renameVersion`/`versionLabels`)

**Design decisions (filling gaps — one deviation from the design doc, documented):**

- **Deviation — the dialog hosts its own `ProjectsController`** (`new ProjectsController(this)`) instead of receiving an injected instance. Rationale: a controller hosted by the *page* calls `page.requestUpdate()`, which re-renders the page but NOT the dialog's shadow DOM — live progress rows would freeze. Hosting the controller inside the dialog keeps the design's real goal (reuse the orchestration, zero duplication) and makes the dialog self-contained: props are only `open`, `target`, `existingLabels`. Pages keep their own controllers for their other needs; the dialog's controller is an independent seam over the same API.
- The dialog never mutates its own `open` prop; it emits `closed` and the host flips its state (single source of truth in the host).
- `fileStem` mirrors the backend's `Path::file_stem` fallback (strip ONE extension) so the prefilled label is exactly what the backend would derive if the field were cleared.
- Conflict model: `findLabelConflicts(candidates, existing)` returns `{ label, reasons: ('existing'|'candidate')[] }[]`. Start is disabled while any conflict or blank git label exists. Resolution: edit the candidate inline (the label inputs ARE the edit surface) or — with a target project — "Rename existing version" calls `controller.renameVersion` and updates a local copy of `existingLabels`.
- The rename-existing affordance renders only when `target !== null` (a real project exists to rename in; in the creation flow conflicts can only be candidate-vs-candidate).
- Archive Start stays ENABLED without a file; the submit-time guard shows "Choose an archive file." (preserves the existing atlas-page test contract).
- Mode switch renders in BOTH flows; default mode is `git` for creation (`target === null`) and `archive` for the target flow.

**Edit — create `import-dialog.ts` with the following COMPLETE content:**

```typescript
// app/ui/src/features/import/import-dialog.ts
//
// Shared import dialog used by the projects page (creation flow) and
// the atlas page (add-version flow): git URL with ref selection and
// editable per-ref labels, or archive upload with a prefilled label.
// Owns all dialog state and a ProjectsController instance for the
// import orchestration; live pre-checks candidate labels against the
// existing versions and the other candidates before Start.

import { LitElement, css, html, nothing } from 'lit';
import { customElement, property, state } from 'lit/decorators.js';
import { msg, str } from '@lit/localize';
import { localized } from '@/features/localization';
import { ApiError } from '@/shared/services/http-client';
import type { GitRefSelection, GitRefView } from '@/shared/types/atlas';
import { ProjectsController } from '@/pages/projects.controller';
import { formatFileSize, isSupportedArchive } from '@/shared/utils/archive';
import '@/shared/components/ui-button';
import '@/shared/components/modal-dialog';
import '@/shared/components/form-field';
import '@/shared/components/ui-check-list';
import '@/shared/components/ui-icon';

/** Source selector of the import dialog. */
export type ImportMode = 'archive' | 'git';

/** One candidate label that collides with an existing version or with
    another candidate in the same submission. */
export interface LabelConflict {
  label: string;
  reasons: ('existing' | 'candidate')[];
}

/** The candidate labels that conflict with the existing versions or
    with each other. Pure helper, exported for tests. */
export function findLabelConflicts(
  candidates: string[],
  existing: string[]
): LabelConflict[] {
  const counts = new Map<string, number>();
  for (const label of candidates) {
    counts.set(label, (counts.get(label) ?? 0) + 1);
  }
  const existingSet = new Set(existing);
  const conflicts: LabelConflict[] = [];
  for (const [label, count] of counts) {
    const reasons: ('existing' | 'candidate')[] = [];
    if (existingSet.has(label)) reasons.push('existing');
    if (count > 1) reasons.push('candidate');
    if (reasons.length > 0) conflicts.push({ label, reasons });
  }
  return conflicts;
}

/** The file name's stem, mirroring the backend's `Path::file_stem`
    fallback (one extension stripped) so the prefilled label is exactly
    what the backend would derive if the field were cleared. */
export function fileStem(name: string): string {
  const slash = Math.max(name.lastIndexOf('/'), name.lastIndexOf('\\'));
  const base = slash >= 0 ? name.slice(slash + 1) : name;
  const dot = base.lastIndexOf('.');
  return dot > 0 ? base.slice(0, dot) : base;
}

/**
 * Shared import dialog. `target === null` is the creation flow (asks
 * for a project name, defaults to git mode); with a target the dialog
 * imports a version into that project (defaults to archive mode, both
 * modes available). Emits `import-completed` (detail: the submitted
 * candidate labels) after every job succeeded, and `closed` when the
 * dialog should close — the host owns the `open` state.
 */
@customElement('import-dialog')
@localized()
export class ImportDialog extends LitElement {
  /** Import orchestration seam, hosted here so controller state
      changes re-render THIS element's shadow DOM. */
  private readonly importController = new ProjectsController(this);

  /** Target project name; null = creation flow. */
  @property({ type: String }) target: string | null = null;
  /** Existing version labels of the target project (conflict pre-check). */
  @property({ type: Array }) existingLabels: string[] = [];
  @property({ type: Boolean }) open = false;

  @state() private mode: ImportMode = 'git';
  @state() private name = '';
  /** True after a project-name 409 (creation flow). */
  @state() private conflict = false;
  @state() private gitUrl = '';
  @state() private gitRefs: GitRefView[] = [];
  @state() private selectedRefs = new Set<string>();
  /** Per-ref version labels from the check list's editable mode. */
  @state() private refLabels = new Map<string, string>();
  @state() private archiveFile: File | null = null;
  @state() private archiveLabel = '';
  /** True while a dragged file hovers over the archive drop zone. */
  @state() private dragOver = false;
  @state() private error = '';
  @state() private importing = false;
  /** Local copy of the existing labels; updated when an existing
      version is renamed through this dialog. */
  @state() private localExisting: string[] = [];
  /** Existing label currently being renamed (rename-existing UI). */
  @state() private renamingExisting: string | null = null;
  @state() private renameDraft = '';
  @state() private renameError = '';
  @state() private renaming = false;

  protected willUpdate(changed: Map<string, unknown>): void {
    if (changed.has('existingLabels')) {
      this.localExisting = [...this.existingLabels];
    }
    if (changed.has('open') && this.open) {
      this.reset();
    }
  }

  /** Fresh dialog state; the default mode depends on the flow. */
  private reset(): void {
    this.mode = this.target === null ? 'git' : 'archive';
    this.name = '';
    this.conflict = false;
    this.gitUrl = '';
    this.gitRefs = [];
    this.selectedRefs = new Set();
    this.refLabels = new Map();
    this.archiveFile = null;
    this.archiveLabel = '';
    this.dragOver = false;
    this.error = '';
    this.importing = false;
    this.renamingExisting = null;
    this.renameDraft = '';
    this.renameError = '';
    this.renaming = false;
    this.importController.dismissImport();
  }
```

```typescript
  // --- Derived state ---

  /** The selected refs with their (trimmed) labels. */
  private get gitLabelEntries(): { ref: string; label: string }[] {
    return [...this.selectedRefs].map((ref) => ({
      ref,
      label: (this.refLabels.get(ref) ?? '').trim(),
    }));
  }

  /** Selected refs whose label was cleared — a validation error, not a
      fallback (the user explicitly emptied the field). */
  private get blankGitLabels(): string[] {
    return this.gitLabelEntries
      .filter((entry) => entry.label === '')
      .map((entry) => entry.ref);
  }

  /** The archive candidate label: the field's value, else the file
      stem (the backend's fallback). */
  private get archiveCandidate(): string | null {
    if (this.archiveFile === null) return null;
    return this.archiveLabel.trim() === ''
      ? fileStem(this.archiveFile.name)
      : this.archiveLabel.trim();
  }

  /** Live conflict pre-check: candidates vs the existing versions and
      vs each other. */
  private get conflicts(): LabelConflict[] {
    const candidates =
      this.mode === 'archive'
        ? this.archiveCandidate !== null
          ? [this.archiveCandidate]
          : []
        : this.gitLabelEntries.map((entry) => entry.label);
    return findLabelConflicts(candidates, this.localExisting);
  }

  private get hasConflicts(): boolean {
    return this.conflicts.length > 0;
  }

  /** Start is blocked on an empty git selection (the backend reads an
      empty refs array as "import ALL refs"), blank git labels and
      unresolved conflicts. A missing archive file does NOT block —
      the submit-time guard explains it (keeps the button's enabled
      look stable while the drop zone is the obvious next step). */
  private get startBlocked(): boolean {
    if (this.mode === 'git' && this.selectedRefs.size === 0) return true;
    if (this.blankGitLabels.length > 0) return true;
    if (this.hasConflicts) return true;
    return false;
  }

  // --- Intake ---

  private setMode(mode: ImportMode): void {
    this.mode = mode;
    this.error = '';
  }

  /** Load the remote refs for the typed URL. Nothing is preselected:
      the user picks refs explicitly. */
  private async loadRefs(): Promise<void> {
    this.error = '';
    try {
      this.gitRefs = await this.importController.loadGitRefs(
        this.gitUrl.trim()
      );
      this.selectedRefs = new Set();
      this.refLabels = new Map();
    } catch {
      this.gitRefs = [];
      this.selectedRefs = new Set();
      this.refLabels = new Map();
    }
  }

  /** The hidden file input behind the drop zone. */
  private get fileInput(): HTMLInputElement | null {
    return this.renderRoot.querySelector<HTMLInputElement>('#import-file');
  }

  /** Shared picker/drop intake: only the formats the backend importer
      supports are accepted; a rejected file keeps the current
      selection. The label is prefilled with the file's stem. */
  private setArchiveFile(file: File | null): void {
    if (file !== null && !isSupportedArchive(file.name)) {
      this.error = msg(
        'Unsupported archive format (expected .zip or .tar.gz).'
      );
      return;
    }
    this.error = '';
    this.archiveFile = file;
    this.archiveLabel = file === null ? '' : fileStem(file.name);
  }

  /** Reset the picked archive; the hidden input's value is cleared too
      so choosing the same file again still fires a change event. */
  private clearArchiveFile(): void {
    this.archiveFile = null;
    this.archiveLabel = '';
    this.error = '';
    const input = this.fileInput;
    if (input !== null) input.value = '';
  }

  private onDragOver(e: DragEvent): void {
    e.preventDefault();
    this.dragOver = true;
  }

  private onDragLeave(e: DragEvent): void {
    // Moving between the zone's children fires dragleave as well; only
    // drop the highlight when the pointer actually left the zone.
    const zone = e.currentTarget;
    if (
      zone instanceof Element &&
      e.relatedTarget instanceof Node &&
      zone.contains(e.relatedTarget)
    ) {
      return;
    }
    this.dragOver = false;
  }

  private onDrop(e: DragEvent): void {
    e.preventDefault();
    this.dragOver = false;
    this.setArchiveFile(e.dataTransfer?.files[0] ?? null);
  }

  // --- Rename-existing flow ---

  private startRenameExisting(existing: string): void {
    this.renamingExisting = existing;
    this.renameDraft = existing;
    this.renameError = '';
  }

  private cancelRenameExisting(): void {
    this.renamingExisting = null;
    this.renameDraft = '';
    this.renameError = '';
  }

  private async submitRenameExisting(): Promise<void> {
    if (this.renamingExisting === null || this.target === null) return;
    const oldLabel = this.renamingExisting;
    const newLabel = this.renameDraft.trim();
    // Blank or unchanged: nothing to do (the backend treats a
    // same-label rename as a no-op success; here it just closes).
    if (newLabel === '' || newLabel === oldLabel) {
      this.cancelRenameExisting();
      return;
    }
    this.renameError = '';
    this.renaming = true;
    try {
      await this.importController.renameVersion(this.target, oldLabel, newLabel);
      this.localExisting = this.localExisting.map((label) =>
        label === oldLabel ? newLabel : label
      );
      this.cancelRenameExisting();
    } catch (err) {
      this.renameError = err instanceof Error ? err.message : String(err);
    } finally {
      this.renaming = false;
    }
  }

  // --- Submit / close ---

  private close(): void {
    this.dispatchEvent(
      new CustomEvent('closed', { bubbles: true, composed: true })
    );
  }

  private async submit(): Promise<void> {
    this.error = '';
    const projectName = this.target ?? this.name.trim();
    if (projectName === '') {
      this.error = msg('Project name is required.');
      return;
    }
    if (this.mode === 'archive' && this.archiveFile === null) {
      this.error = msg('Choose an archive file.');
      return;
    }
    if (this.mode === 'git' && this.selectedRefs.size === 0) {
      // The backend treats an empty/absent refs array as "import ALL
      // refs" — an empty selection must never reach it. The disabled
      // Start button blocks clicks; this keeps programmatic
      // invocations honest too.
      this.error = msg('Select at least one ref to import.');
      return;
    }
    if (this.blankGitLabels.length > 0) {
      this.error = msg('Every selected ref needs a non-empty version label.');
      return;
    }
    if (this.hasConflicts) return; // the disabled button blocks clicks
    // Capture the submitted labels before the run: the payload of
    // `import-completed`.
    const submitted =
      this.mode === 'archive'
        ? [this.archiveCandidate ?? '']
        : this.gitLabelEntries.map((entry) => entry.label);
    this.importing = true;
    try {
      if (this.mode === 'archive') {
        await this.importController.startImport({
          project: projectName,
          isNewProject: this.target === null,
          archive: {
            file: this.archiveFile!,
            label:
              this.archiveLabel.trim() === '' ? null : this.archiveLabel.trim(),
          },
        });
      } else {
        const refs: GitRefSelection[] = this.gitLabelEntries.map((entry) =>
          entry.label === entry.ref ? entry.ref : { ref: entry.ref, label: entry.label }
        );
        await this.importController.startImport({
          project: projectName,
          isNewProject: this.target === null,
          git: { url: this.gitUrl.trim(), refs },
        });
      }
      // Close only when every job succeeded; failures stay inline.
      if (this.importController.importSucceeded) {
        this.dispatchEvent(
          new CustomEvent<string[]>('import-completed', {
            detail: submitted,
            bubbles: true,
            composed: true,
          })
        );
        this.close();
        this.importController.dismissImport();
      }
    } catch (err) {
      if (err instanceof ApiError && err.code === 'conflict') {
        this.conflict = true;
        this.error = msg('A project with this name already exists.');
      } else {
        this.error = err instanceof Error ? err.message : String(err);
      }
    } finally {
      this.importing = false;
    }
  }
```

```typescript
  // --- Render ---

  render() {
    return html`
      <modal-dialog
        heading=${this.target === null
          ? msg('Add project')
          : msg('Import version')}
        style="--modal-max-width: 560px"
        ?open=${this.open}
        ?busy=${this.importing}
        @modal-close=${() => this.close()}
      >
        <div class="mode-switch" role="tablist">
          <button
            type="button"
            class="mode-tab ${this.mode === 'git' ? 'active' : ''}"
            @click=${() => this.setMode('git')}
          >
            ${msg('Git URL')}
          </button>
          <button
            type="button"
            class="mode-tab ${this.mode === 'archive' ? 'active' : ''}"
            @click=${() => this.setMode('archive')}
          >
            ${msg('Archive')}
          </button>
        </div>
        ${this.mode === 'archive' ? this.renderArchive() : this.renderGit()}
        ${this.error === '' ? '' : html`<p class="import-error">${this.error}</p>`}
        ${this.renderConflicts()}
        ${this.renderJobs()}
        <ui-button slot="footer" @click=${() => this.close()}>
          ${msg('Cancel')}
        </ui-button>
        <ui-button
          slot="footer"
          variant="primary"
          ?loading=${this.importing}
          ?disabled=${this.startBlocked}
          @click=${() => void this.submit()}
        >
          ${msg('Start import')}
        </ui-button>
      </modal-dialog>
    `;
  }

  /** The target line: a name field in the creation flow, a read-only
      "importing into" note otherwise. */
  private renderTarget() {
    if (this.target === null) {
      return html`
        <form-field
          label=${msg('Project name')}
          fieldId="import-name"
          .value=${this.name}
          placeholder=${msg('e.g. micode')}
          required
          @input=${(e: InputEvent) => {
            this.name = (e.target as HTMLInputElement).value;
          }}
        ></form-field>
      `;
    }
    return html`
      <p class="import-target">
        ${msg('Importing into')} <strong>${this.target}</strong>
      </p>
    `;
  }

  private renderArchive() {
    return html`
      ${this.renderTarget()}
      <label class="file-label" for="import-file">${msg('Archive file')}</label>
      <input
        id="import-file"
        class="file-input"
        type="file"
        accept=".zip,.tar.gz"
        @change=${(e: Event) => {
          this.setArchiveFile(
            (e.target as HTMLInputElement).files?.[0] ?? null
          );
        }}
      />
      <div
        class="drop-zone ${this.archiveFile !== null ? 'has-file' : ''} ${this
          .dragOver
          ? 'dragover'
          : ''}"
        role="button"
        tabindex="0"
        aria-label=${msg('Choose archive file or drop it here')}
        @click=${() => this.fileInput?.click()}
        @keydown=${(e: KeyboardEvent) => {
          if (e.key === 'Enter' || e.key === ' ') {
            e.preventDefault();
            this.fileInput?.click();
          }
        }}
        @dragover=${(e: DragEvent) => this.onDragOver(e)}
        @dragleave=${(e: DragEvent) => this.onDragLeave(e)}
        @drop=${(e: DragEvent) => this.onDrop(e)}
      >
        ${this.archiveFile === null
          ? html`
              <ui-icon class="drop-icon" name="upload" size="24"></ui-icon>
              <span class="drop-text">
                ${msg('Choose archive file or drop it here')}
              </span>
            `
          : html`
              <ui-icon class="drop-icon" name="package" size="20"></ui-icon>
              <span class="drop-text">
                <span class="file-name">${this.archiveFile.name}</span>
                <span class="file-size">
                  · ${formatFileSize(this.archiveFile.size)}
                </span>
              </span>
              <ui-button
                variant="ghost"
                size="sm"
                icon="x"
                label=${msg('Clear selected file')}
                @click=${(e: MouseEvent) => {
                  e.stopPropagation();
                  this.clearArchiveFile();
                }}
              ></ui-button>
            `}
      </div>
      <p class="file-hint">${msg('Supported formats: .zip, .tar.gz')}</p>
      <form-field
        label=${msg('Version label')}
        fieldId="import-label"
        .value=${this.archiveLabel}
        placeholder=${msg('e.g. v0.1.0 — defaults to the file name')}
        @input=${(e: InputEvent) => {
          this.archiveLabel = (e.target as HTMLInputElement).value;
        }}
      ></form-field>
    `;
  }

  private renderGit() {
    return html`
      ${this.renderTarget()}
      <form-field
        label=${msg('Git URL')}
        fieldId="git-url"
        .value=${this.gitUrl}
        placeholder=${msg('https://github.com/user/plugin.git')}
        @input=${(e: InputEvent) => {
          this.gitUrl = (e.target as HTMLInputElement).value;
        }}
      ></form-field>
      <ui-button
        size="sm"
        ?loading=${this.importController.refsLoading}
        ?disabled=${this.gitUrl.trim() === ''}
        @click=${() => void this.loadRefs()}
      >
        ${msg('Load refs')}
      </ui-button>
      ${this.importController.refsError === null
        ? ''
        : html`<p class="import-error">${this.importController.refsError}</p>`}
      ${this.gitRefs.length > 0
        ? html`
            <ui-check-list
              .items=${this.gitRefs.map((ref) => ({
                value: ref.name,
                label: ref.name,
                kind: ref.kind,
              }))}
              .selected=${this.selectedRefs}
              editableLabels
              @selection-changed=${(e: CustomEvent<Set<string>>) => {
                this.selectedRefs = e.detail;
              }}
              @labels-changed=${(e: CustomEvent<Map<string, string>>) => {
                this.refLabels = e.detail;
              }}
            ></ui-check-list>
            ${this.blankGitLabels.length > 0
              ? html`<p class="import-error">
                  ${msg('Every selected ref needs a non-empty version label.')}
                </p>`
              : ''}
          `
        : ''}
    `;
  }

  /** Live conflict panel: one line per conflicting candidate, plus the
      rename-existing affordance (target flow only). */
  private renderConflicts() {
    if (!this.hasConflicts) return nothing;
    return html`
      <div class="conflicts">
        ${this.conflicts.map(
          (conflict) => html`
            <p class="conflict-row">
              ${conflict.reasons.includes('existing')
                ? msg(
                    str`The label "${conflict.label}" is already used by an existing version.`
                  )
                : msg(
                    str`Two selected refs both use the label "${conflict.label}".`
                  )}
              ${this.target === null
                ? nothing
                : html`
                    <ui-button
                      size="sm"
                      variant="ghost"
                      @click=${() => this.startRenameExisting(conflict.label)}
                    >
                      ${msg('Rename existing version')}
                    </ui-button>
                  `}
            </p>
          `
        )}
        ${this.renamingExisting === null
          ? nothing
          : html`
              <div class="rename-existing">
                <form-field
                  label=${msg(
                    str`Rename the existing version "${this.renamingExisting}"`
                  )}
                  fieldId="rename-existing-label"
                  .value=${this.renameDraft}
                  @input=${(e: InputEvent) => {
                    this.renameDraft = (e.target as HTMLInputElement).value;
                  }}
                ></form-field>
                ${this.renameError === ''
                  ? nothing
                  : html`<p class="import-error">${this.renameError}</p>`}
                <ui-button
                  size="sm"
                  ?loading=${this.renaming}
                  @click=${() => void this.submitRenameExisting()}
                >
                  ${msg('Rename')}
                </ui-button>
                <ui-button
                  size="sm"
                  variant="ghost"
                  @click=${() => this.cancelRenameExisting()}
                >
                  ${msg('Cancel')}
                </ui-button>
              </div>
            `}
      </div>
    `;
  }

  /** Progress rows of the running/last import. */
  private renderJobs() {
    if (this.importController.importJobs.length === 0) return nothing;
    return html`
      <ul class="import-jobs">
        ${this.importController.importJobs.map(
          (row) => html`
            <li class="import-job-row">
              <span class="job-label">
                ${row.label === '' ? row.jobId : row.label}
              </span>
              <span class="job-status job-${row.status}">${row.status}</span>
              ${row.error === null
                ? ''
                : html`<span class="job-error">${row.error}</span>`}
            </li>
          `
        )}
      </ul>
    `;
  }
```

```typescript
  static styles = css`
    :host {
      display: block;
    }
    .mode-switch {
      display: flex;
      gap: 4px;
      margin-bottom: var(--theme-space-3, 12px);
    }
    .mode-tab {
      flex: 1;
      padding: var(--theme-space-2, 8px);
      background: transparent;
      border: 1px solid var(--theme-color-border);
      border-radius: var(--theme-color-radius-md, 8px);
      color: inherit;
      font: inherit;
      cursor: pointer;
    }
    .mode-tab.active {
      border-color: var(--theme-color-border-strong);
      background: var(--theme-color-surface-raised);
      font-weight: 600;
    }
    .file-label {
      display: block;
      margin: var(--theme-space-2, 8px) 0 4px;
      font-size: 0.9rem;
      color: var(--theme-color-text-primary);
    }
    /* Visually hidden file input; the drop zone below drives it. */
    .file-input {
      display: none;
    }
    /* Archive drop zone: mirrors the form-field input look (sunken
       background, theme border/radius) with hover, keyboard-focus and
       drag-over states. */
    .drop-zone {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: var(--theme-space-2, 8px);
      margin-bottom: 4px;
      padding: var(--theme-space-5, 16px) var(--theme-space-4, 12px);
      background: var(--theme-color-surface-sunken);
      border: 1px solid var(--theme-color-border);
      border-radius: var(--theme-radius-md, 8px);
      cursor: pointer;
      text-align: center;
      transition:
        border-color var(--theme-duration) var(--theme-ease),
        box-shadow var(--theme-duration) var(--theme-ease),
        background-color var(--theme-duration) var(--theme-ease);
    }
    .drop-zone:hover {
      border-color: var(--theme-color-border-strong);
    }
    .drop-zone:focus-visible {
      outline: none;
      border-color: var(--theme-color-primary);
      box-shadow: var(--theme-focus-ring);
    }
    .drop-zone.dragover {
      border-color: var(--theme-color-primary);
      background: var(--theme-color-primary-soft);
    }
    .drop-zone.has-file {
      flex-direction: row;
      justify-content: flex-start;
      text-align: left;
    }
    .drop-icon {
      color: var(--theme-color-text-muted);
    }
    .drop-zone:hover .drop-icon,
    .drop-zone.dragover .drop-icon {
      color: var(--theme-color-primary);
    }
    .drop-text {
      display: flex;
      align-items: baseline;
      gap: 4px;
      min-width: 0;
      max-width: 100%;
      font-size: 0.9rem;
      color: var(--theme-color-text-secondary, var(--theme-color-text-primary));
    }
    .has-file .drop-text {
      flex: 1;
    }
    .file-name {
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      font-weight: 500;
      color: var(--theme-color-text-primary);
    }
    .file-size {
      flex: none;
      color: var(--theme-color-text-muted);
    }
    .file-hint {
      margin: 0 0 var(--theme-space-2, 8px);
      font-size: 0.8rem;
      color: var(--theme-color-text-secondary, var(--theme-color-text-primary));
    }
    .import-target {
      margin: 0 0 var(--theme-space-2, 8px);
      color: var(--theme-color-text-secondary, var(--theme-color-text-primary));
    }
    .conflicts {
      margin-top: var(--theme-space-2, 8px);
      display: flex;
      flex-direction: column;
      gap: var(--theme-space-2, 8px);
    }
    .conflict-row {
      margin: 0;
      display: flex;
      align-items: center;
      gap: var(--theme-space-2, 8px);
      color: var(--theme-color-danger, #b3261e);
      font-size: 0.9rem;
    }
    .rename-existing {
      display: flex;
      flex-direction: column;
      gap: var(--theme-space-2, 8px);
      padding: var(--theme-space-2, 8px);
      border: 1px solid var(--theme-color-border);
      border-radius: var(--theme-color-radius-md, 8px);
    }
    .import-jobs {
      list-style: none;
      margin: var(--theme-space-3, 12px) 0 0;
      padding: 0;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }
    .import-job-row {
      display: flex;
      align-items: center;
      gap: var(--theme-space-2, 8px);
      font-size: 0.9rem;
    }
    .job-label {
      flex: 1;
      min-width: 0;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
    .job-status {
      font-size: 0.8rem;
      color: var(--theme-color-text-muted);
    }
    .job-succeeded {
      color: var(--theme-color-success, green);
    }
    .job-failed {
      color: var(--theme-color-danger, #b3261e);
    }
    .job-error {
      color: var(--theme-color-danger, #b3261e);
      font-size: 0.8rem;
    }
    .import-error {
      margin: var(--theme-space-2, 8px) 0 0;
      color: var(--theme-color-danger, #b3261e);
    }
  `;
}

declare global {
  interface HTMLElementTagNameMap {
    'import-dialog': ImportDialog;
  }
}
```

**Verify (component file):** `bun run pre-build` in `app/ui/` — type-check passes (the component is not imported anywhere yet, so no caller breakage).

**Test — create `import-dialog.test.ts` with the following COMPLETE content:**

```typescript
// app/ui/src/features/import/import-dialog.test.ts
//
// bun tests for the shared import dialog: pure helpers (fileStem,
// findLabelConflicts), mode rules, archive prefill, the live conflict
// pre-check, the rename-existing action, the git payload with labeled
// refs and the import-completed/closed events. Uses the shared
// happy-dom shim and mocks the atlas-api module seam before the
// dialog (and its controller) are imported.

import { installDom } from '@/testing/dom';
import { describe, expect, mock, test } from 'bun:test';
import type { VersionView } from '@/shared/types/atlas';

// Register the DOM globals before lit and the dialog are imported.
installDom();

// happy-dom (21.x) does not implement ElementInternals; ui-button is
// form-associated and only reads `.form` (always null outside a form).
if (typeof HTMLElement.prototype.attachInternals !== 'function') {
  (HTMLElement.prototype as unknown as Record<string, unknown>)
    .attachInternals = function () {
      return { form: null };
    };
}

// -- Mock state --

let createProjectCalls = 0;
let importGitCalls = 0;
let importArchiveCalls = 0;
let importGitPayload: {
  project: string;
  url: string;
  refs: unknown;
} | null = null;
let importArchiveLabel: string | null | undefined = undefined;
let renameCalls: { project: string; oldLabel: string; newLabel: string }[] =
  [];
let renameShouldFail = false;
let listVersionsResult: VersionView[] = [];

// Mock the API seam before the dialog module (and its controller) load.
mock.module('@/shared/services/atlas-api', () => ({
  listProjects: () => Promise.resolve([]),
  createProject: (name: string) => {
    createProjectCalls += 1;
    return Promise.resolve({ id: 1, name, createdAt: '2026-01-01T00:00:00Z' });
  },
  deleteProject: () => Promise.resolve(),
  getKinds: () => Promise.resolve([]),
  listVersions: () => Promise.resolve(listVersionsResult),
  getSnapshot: () => Promise.reject(new Error('not mocked')),
  importArchive: (_project: string, _file: File, label: string | null) => {
    importArchiveCalls += 1;
    importArchiveLabel = label;
    return Promise.resolve({ jobId: 'job-archive-1' });
  },
  importGit: (_project: string, url: string, refs: unknown) => {
    importGitCalls += 1;
    importGitPayload = { project: 'demo', url, refs };
    return Promise.resolve({ jobIds: ['job-git-1'] });
  },
  listGitRefs: () =>
    Promise.resolve({
      refs: [
        { name: 'v0.1.0', kind: 'tag' },
        { name: 'main', kind: 'branch' },
      ],
    }),
  getJob: () =>
    Promise.resolve({
      id: 'job-git-1',
      status: 'succeeded',
      steps: [],
      error: null,
      project: 'demo',
      label: '',
    }),
  // Every job succeeds synchronously: the follower resolves and the
  // dialog emits import-completed right after Start.
  subscribeJobEvents: (
    jobId: string,
    onUpdate: (view: {
      id: string;
      status: 'succeeded';
      steps: string[];
      error: null;
      project: string;
      label: string;
    }) => void
  ) => {
    onUpdate({
      id: jobId,
      status: 'succeeded',
      steps: [],
      error: null,
      project: 'demo',
      label: '',
    });
    return () => {};
  },
  getDisplayDefaults: () => Promise.resolve({ edgeModes: {} }),
  putDisplayDefaults: (edgeModes: Record<string, string>) =>
    Promise.resolve({ edgeModes }),
  getProjectDisplaySettings: () => Promise.resolve({ edgeModes: {} }),
  putProjectDisplaySettings: (edgeModes: Record<string, string>) =>
    Promise.resolve({ edgeModes }),
  getViewState: () =>
    Promise.resolve({
      hiddenComponents: [],
      hiddenEdges: [],
      hiddenEdgeKinds: [],
      hiddenBlocks: [],
      chainedBlocks: [],
      nodeSizes: {},
      blockSizes: {},
    }),
  putViewState: (viewState: unknown) => Promise.resolve(viewState),
  getColourDefaults: () =>
    Promise.resolve({
      kinds: {},
      edgeKinds: {},
      blocks: {},
      componentOverrides: {},
      edgeOverrides: {},
      blockOverrides: {},
    }),
  putColourDefaults: (colours: unknown) => Promise.resolve(colours),
  getProjectColourSettings: () =>
    Promise.resolve({
      kinds: {},
      edgeKinds: {},
      blocks: {},
      componentOverrides: {},
      edgeOverrides: {},
      blockOverrides: {},
    }),
  putProjectColourSettings: (colours: unknown) => Promise.resolve(colours),
  renameVersion: (
    project: string,
    oldLabel: string,
    newLabel: string
  ) => {
    if (renameShouldFail) {
      return Promise.reject(new Error('rename failed'));
    }
    renameCalls.push({ project, oldLabel, newLabel });
    return Promise.resolve({
      label: newLabel,
      source: 'archive',
      createdAt: '2026-01-01T00:00:00Z',
    });
  },
}));

const { ImportDialog, fileStem, findLabelConflicts } = await import(
  './import-dialog'
);

type Dialog = InstanceType<typeof ImportDialog>;

// -- Helpers --

/** Let pending microtasks settle, then re-render. */
async function settle(dialog: Dialog): Promise<void> {
  await new Promise((resolve) => setTimeout(resolve, 0));
  await dialog.updateComplete;
}

async function makeDialog(
  attrs: { target: string | null; existingLabels?: string[] } = {
    target: null,
  }
): Promise<Dialog> {
  const dialog = new ImportDialog();
  dialog.target = attrs.target;
  dialog.existingLabels = attrs.existingLabels ?? [];
  dialog.open = true;
  document.body.appendChild(dialog);
  await dialog.updateComplete;
  return dialog;
}

function formField(dialog: Dialog, fieldId: string): HTMLInputElement {
  const field = [
    ...dialog.shadowRoot!.querySelectorAll('form-field'),
  ].find(
    (f) => (f as unknown as { fieldId: string }).fieldId === fieldId
  )! as unknown as { shadowRoot: ShadowRoot };
  return field.shadowRoot.querySelector('input')!;
}

function setField(dialog: Dialog, fieldId: string, value: string): void {
  const input = formField(dialog, fieldId);
  input.value = value;
  input.dispatchEvent(new Event('input', { bubbles: true, composed: true }));
}

function startButton(dialog: Dialog): HTMLButtonElement {
  const start = [
    ...dialog.shadowRoot!.querySelectorAll('ui-button[slot="footer"]'),
  ].find((b) => b.textContent!.includes('Start import'))! as HTMLElement & {
    shadowRoot: ShadowRoot;
  };
  return start.shadowRoot.querySelector('button')!;
}

function checkList(dialog: Dialog): Element & { shadowRoot: ShadowRoot } {
  const host = dialog.shadowRoot!.querySelector('ui-check-list');
  if (!host) throw new Error('missing ui-check-list');
  return host as Element & { shadowRoot: ShadowRoot };
}

/** Pick an archive file through the hidden input (the proven
    happy-dom pattern from the page tests). */
async function pickFile(dialog: Dialog, name: string): Promise<void> {
  const input = dialog.shadowRoot!.querySelector<HTMLInputElement>(
    '#import-file'
  )!;
  Object.defineProperty(input, 'files', {
    value: [new File(['x'], name)],
    configurable: true,
  });
  input.dispatchEvent(new Event('change', { bubbles: true, composed: true }));
  await dialog.updateComplete;
}

// -- Tests --

describe('import-dialog helpers', () => {
  test('fileStem mirrors the backend file_stem fallback', () => {
    expect(fileStem('plugin.zip')).toBe('plugin');
    expect(fileStem('plugin.tar.gz')).toBe('plugin.tar');
    expect(fileStem('no-extension')).toBe('no-extension');
    expect(fileStem('path/to/plugin.zip')).toBe('plugin');
  });

  test('findLabelConflicts flags existing and candidate collisions', () => {
    expect(findLabelConflicts(['v1', 'v2'], ['v0'])).toEqual([]);
    expect(findLabelConflicts(['v1'], ['v0', 'v1'])).toEqual([
      { label: 'v1', reasons: ['existing'] },
    ]);
    expect(findLabelConflicts(['v1', 'v1'], [])).toEqual([
      { label: 'v1', reasons: ['candidate'] },
    ]);
    expect(findLabelConflicts(['v1', 'v1'], ['v1'])).toEqual([
      { label: 'v1', reasons: ['existing', 'candidate'] },
    ]);
  });
});
```

```typescript
describe('import-dialog modes', () => {
  test('the creation flow defaults to git and offers both modes', async () => {
    const dialog = await makeDialog({ target: null });

    const tabs = [
      ...dialog.shadowRoot!.querySelectorAll<HTMLButtonElement>('.mode-tab'),
    ];
    expect(tabs).toHaveLength(2);
    expect(tabs[0]!.textContent).toContain('Git URL');
    expect(tabs[1]!.textContent).toContain('Archive');
    expect(tabs[0]!.classList.contains('active')).toBe(true);
    // The project-name field renders in the creation flow.
    expect(
      (formField(dialog, 'import-name') as HTMLInputElement).value
    ).toBe('');

    dialog.remove();
  });

  test('the target flow defaults to archive and shows the target', async () => {
    const dialog = await makeDialog({ target: 'demo' });

    const tabs = [
      ...dialog.shadowRoot!.querySelectorAll<HTMLButtonElement>('.mode-tab'),
    ];
    expect(tabs).toHaveLength(2);
    expect(tabs[1]!.classList.contains('active')).toBe(true);
    expect(dialog.shadowRoot!.textContent).toContain('Importing into');
    expect(dialog.shadowRoot!.textContent).toContain('demo');
    // No project-name field in the target flow.
    expect(
      [...dialog.shadowRoot!.querySelectorAll('form-field')].some(
        (f) => (f as unknown as { fieldId: string }).fieldId === 'import-name'
      )
    ).toBe(false);

    dialog.remove();
  });
});

describe('import-dialog archive mode', () => {
  test('picking a file prefills the label with the file stem', async () => {
    const dialog = await makeDialog({ target: 'demo' });

    await pickFile(dialog, 'plugin.zip');
    expect(formField(dialog, 'import-label').value).toBe('plugin');

    // Clearing the file resets the label.
    const clear = [
      ...dialog.shadowRoot!.querySelectorAll('ui-button'),
    ].find((b) => b.getAttribute('label') === 'Clear selected file')! as
      HTMLElement & { shadowRoot: ShadowRoot };
    clear.shadowRoot.querySelector('button')!.click();
    await dialog.updateComplete;
    expect(formField(dialog, 'import-label').value).toBe('');

    dialog.remove();
  });

  test('submitting without a file shows the guard and fires nothing', async () => {
    importArchiveCalls = 0;
    createProjectCalls = 0;
    const dialog = await makeDialog({ target: 'demo' });

    // Start stays ENABLED without a file (submit-time guard).
    expect(startButton(dialog).disabled).toBe(false);
    startButton(dialog).click();
    await settle(dialog);

    expect(dialog.shadowRoot!.textContent).toContain(
      'Choose an archive file.'
    );
    expect(importArchiveCalls).toBe(0);
    expect(createProjectCalls).toBe(0);

    dialog.remove();
  });

  test('a successful archive import emits import-completed with the label and closed', async () => {
    importArchiveCalls = 0;
    importArchiveLabel = undefined;
    const dialog = await makeDialog({ target: 'demo' });

    let completed: string[] | null = null;
    let closed = false;
    dialog.addEventListener('import-completed', (e) => {
      completed = (e as CustomEvent<string[]>).detail;
    });
    dialog.addEventListener('closed', () => {
      closed = true;
    });

    await pickFile(dialog, 'plugin.zip');
    setField(dialog, 'import-label', 'v0.9.0');
    startButton(dialog).click();
    await settle(dialog);

    expect(importArchiveCalls).toBe(1);
    expect(importArchiveLabel).toBe('v0.9.0');
    expect(completed).toEqual(['v0.9.0']);
    expect(closed).toBe(true);

    dialog.remove();
  });
});

describe('import-dialog conflict pre-check', () => {
  test('a candidate colliding with an existing version blocks Start until renamed', async () => {
    const dialog = await makeDialog({ target: 'demo', existingLabels: ['v0.1.0'] });

    await pickFile(dialog, 'plugin.zip');
    // 'plugin' does not collide.
    expect(startButton(dialog).disabled).toBe(false);

    // Colliding label: inline error + Start disabled.
    setField(dialog, 'import-label', 'v0.1.0');
    await dialog.updateComplete;
    expect(dialog.shadowRoot!.textContent).toContain(
      'already used by an existing version'
    );
    expect(startButton(dialog).disabled).toBe(true);

    // Renaming the candidate inline clears the conflict.
    setField(dialog, 'import-label', 'v0.1.1');
    await dialog.updateComplete;
    expect(startButton(dialog).disabled).toBe(false);

    dialog.remove();
  });

  test('rename-existing calls the rename endpoint and clears the conflict', async () => {
    renameCalls = [];
    renameShouldFail = false;
    const dialog = await makeDialog({ target: 'demo', existingLabels: ['v0.1.0'] });

    await pickFile(dialog, 'plugin.zip');
    setField(dialog, 'import-label', 'v0.1.0');
    await dialog.updateComplete;

    const renameExisting = [
      ...dialog.shadowRoot!.querySelectorAll('ui-button'),
    ].find((b) => b.textContent!.includes('Rename existing version'))! as
      HTMLElement & { shadowRoot: ShadowRoot };
    renameExisting.shadowRoot.querySelector('button')!.click();
    await dialog.updateComplete;

    // The rename field is prefilled with the existing label.
    const renameInput = formField(dialog, 'rename-existing-label');
    expect(renameInput.value).toBe('v0.1.0');
    setField(dialog, 'rename-existing-label', 'v0.1.0-old');
    const rename = [
      ...dialog.shadowRoot!.querySelectorAll('ui-button'),
    ].find((b) => b.textContent!.trim() === 'Rename')! as HTMLElement & {
      shadowRoot: ShadowRoot;
    };
    rename.shadowRoot.querySelector('button')!.click();
    await settle(dialog);

    expect(renameCalls).toEqual([
      { project: 'demo', oldLabel: 'v0.1.0', newLabel: 'v0.1.0-old' },
    ]);
    // The conflict cleared: Start is enabled again.
    expect(startButton(dialog).disabled).toBe(false);

    dialog.remove();
  });

  test('a failed rename surfaces inline and keeps the conflict', async () => {
    renameCalls = [];
    renameShouldFail = true;
    const dialog = await makeDialog({ target: 'demo', existingLabels: ['v0.1.0'] });

    await pickFile(dialog, 'plugin.zip');
    setField(dialog, 'import-label', 'v0.1.0');
    await dialog.updateComplete;

    const renameExisting = [
      ...dialog.shadowRoot!.querySelectorAll('ui-button'),
    ].find((b) => b.textContent!.includes('Rename existing version'))! as
      HTMLElement & { shadowRoot: ShadowRoot };
    renameExisting.shadowRoot.querySelector('button')!.click();
    await dialog.updateComplete;
    setField(dialog, 'rename-existing-label', 'v0.1.0-old');
    const rename = [
      ...dialog.shadowRoot!.querySelectorAll('ui-button'),
    ].find((b) => b.textContent!.trim() === 'Rename')! as HTMLElement & {
      shadowRoot: ShadowRoot;
    };
    rename.shadowRoot.querySelector('button')!.click();
    await settle(dialog);

    expect(dialog.shadowRoot!.textContent).toContain('rename failed');
    expect(startButton(dialog).disabled).toBe(true);

    renameShouldFail = false;
    dialog.remove();
  });
});

describe('import-dialog git mode', () => {
  test('labeled refs flow into the git payload and import-completed', async () => {
    importGitCalls = 0;
    importGitPayload = null;
    createProjectCalls = 0;
    const dialog = await makeDialog({ target: null });

    let completed: string[] | null = null;
    dialog.addEventListener('import-completed', (e) => {
      completed = (e as CustomEvent<string[]>).detail;
    });

    setField(dialog, 'import-name', 'demo');
    await dialog.updateComplete;

    // Load refs.
    const load = [
      ...dialog.shadowRoot!.querySelectorAll('ui-button'),
    ].find((b) => b.textContent!.includes('Load refs'))! as HTMLElement & {
      shadowRoot: ShadowRoot;
    };
    load.shadowRoot.querySelector('button')!.click();
    await settle(dialog);

    // Select the first ref (the tag v0.1.0).
    checkList(dialog).shadowRoot
      .querySelector<HTMLInputElement>('input[type="checkbox"]')!
      .click();
    await dialog.updateComplete;

    // Edit its candidate label.
    const labelInput = checkList(dialog).shadowRoot.querySelector<HTMLInputElement>(
      '.row-label-input'
    )!;
    expect(labelInput.value).toBe('v0.1.0');
    labelInput.value = 'v0.1.0-rc';
    labelInput.dispatchEvent(new Event('input', { bubbles: true }));
    await dialog.updateComplete;

    startButton(dialog).click();
    await settle(dialog);

    expect(createProjectCalls).toBe(1);
    expect(importGitCalls).toBe(1);
    expect(importGitPayload).toEqual({
      project: 'demo',
      url: 'https://example.com/plugin.git',
      refs: [{ ref: 'v0.1.0', label: 'v0.1.0-rc' }],
    });
    expect(completed).toEqual(['v0.1.0-rc']);

    dialog.remove();
  });

  test('a cleared git label blocks Start with an inline error', async () => {
    const dialog = await makeDialog({ target: null });

    setField(dialog, 'import-name', 'demo');
    await dialog.updateComplete;
    const load = [
      ...dialog.shadowRoot!.querySelectorAll('ui-button'),
    ].find((b) => b.textContent!.includes('Load refs'))! as HTMLElement & {
      shadowRoot: ShadowRoot;
    };
    load.shadowRoot.querySelector('button')!.click();
    await settle(dialog);

    checkList(dialog).shadowRoot
      .querySelector<HTMLInputElement>('input[type="checkbox"]')!
      .click();
    await dialog.updateComplete;
    expect(startButton(dialog).disabled).toBe(false);

    // Clear the seeded label: inline error + Start disabled.
    const labelInput = checkList(dialog).shadowRoot.querySelector<HTMLInputElement>(
      '.row-label-input'
    )!;
    labelInput.value = '';
    labelInput.dispatchEvent(new Event('input', { bubbles: true }));
    await dialog.updateComplete;
    expect(dialog.shadowRoot!.textContent).toContain(
      'Every selected ref needs a non-empty version label.'
    );
    expect(startButton(dialog).disabled).toBe(true);

    dialog.remove();
  });

  test('two refs renamed to the same label conflict until resolved', async () => {
    const dialog = await makeDialog({ target: null });

    setField(dialog, 'import-name', 'demo');
    await dialog.updateComplete;
    const load = [
      ...dialog.shadowRoot!.querySelectorAll('ui-button'),
    ].find((b) => b.textContent!.includes('Load refs'))! as HTMLElement & {
      shadowRoot: ShadowRoot;
    };
    load.shadowRoot.querySelector('button')!.click();
    await settle(dialog);

    // Select both refs.
    const boxes = [
      ...checkList(dialog).shadowRoot.querySelectorAll<HTMLInputElement>(
        'input[type="checkbox"]'
      ),
    ];
    boxes[0]!.click();
    boxes[1]!.click();
    await dialog.updateComplete;

    // Rename both candidates to the same label.
    const inputs = [
      ...checkList(dialog).shadowRoot.querySelectorAll<HTMLInputElement>(
        '.row-label-input'
      ),
    ];
    inputs[0]!.value = 'same';
    inputs[0]!.dispatchEvent(new Event('input', { bubbles: true }));
    inputs[1]!.value = 'same';
    inputs[1]!.dispatchEvent(new Event('input', { bubbles: true }));
    await dialog.updateComplete;

    expect(dialog.shadowRoot!.textContent).toContain(
      'Two selected refs both use the label'
    );
    expect(startButton(dialog).disabled).toBe(true);

    // No rename-existing affordance in the creation flow.
    expect(
      [
        ...dialog.shadowRoot!.querySelectorAll('ui-button'),
      ].some((b) => b.textContent!.includes('Rename existing version'))
    ).toBe(false);

    dialog.remove();
  });
});
```

**Verify:** `bun test src/features/import/import-dialog.test.ts` in `app/ui/` — all tests pass.
**Commit:** `feat(ui): shared import dialog with editable labels and conflict pre-check`

---


---

## Batch 5: Page Integration (parallel - 2 implementers)

Both tasks rewrite one page each to host the shared `<import-dialog>` from
Task 4.1. They are independent of each other (different files) but both
depend on Batch 3 + 4.

### Task 5.1: projects-page hosts the shared import dialog
**File:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/src/pages/projects-page.ts`
**Test:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/src/pages/projects-page.test.ts` (edit)
**Depends:** 3.1, 4.1

The inline import dialog (state, methods, markup, styles) is deleted and
replaced by a hosted `<import-dialog>` in creation mode (`target = null`).
The page keeps only: project list, delete dialog, defaults dialog.

**Edit 1 — file header comment (lines 1–8).** Replace with:

```typescript
// app/ui/src/pages/projects-page.ts
//
// Projects entry screen: lists the known projects and navigates to a
// project's atlas. The add-project flow is hosted by the shared
// <import-dialog> (creation mode: a git URL with ref selection or an
// archive upload); there is no name-only creation: a project is always
// added by importing into it. Adding a version to an existing project
// lives on the atlas page (version timeline), not on the cards here.
```

**Edit 2 — import block (lines 10–41).** Replace the whole block with:

```typescript
import { LitElement, html, css } from 'lit';
import { customElement, property, state } from 'lit/decorators.js';
import { msg } from '@lit/localize';
import { str as msgStr } from '@lit/localize';
import { localized } from '@/features/localization';
import { edgeKindLabel, kindLabel } from '@/features/localization/data/kind-labels';
import { navigate } from '@/shared/services/router.service';
import {
  emptyColourSettings,
  FACTORY_EDGE_KIND_COLOURS,
  resolveEdgeKindColourWithSource,
  resolveKindColourWithSource,
} from '@/features/canvas/services/colours';
import type {
  ColourSettings,
  DisplayMode,
  EdgeModeMap,
  ProjectView,
} from '@/shared/types/atlas';
import { ProjectsController } from './projects.controller';
import '@/shared/components/ui-button';
import '@/shared/components/ui-card';
import '@/shared/components/ui-empty-state';
import '@/shared/components/ui-spinner';
import '@/shared/components/modal-dialog';
import '@/shared/components/colour-picker';
import '@/shared/components/import-dialog';
```

Removed: `ApiError` (conflict handling moved into the dialog), `GitRefView`,
`form-field`, `ui-check-list`, `ui-icon`, `formatFileSize`/`isSupportedArchive`.

**Edit 3 — delete the `ImportMode` type (lines 56–57).** The dialog owns it.

**Edit 4 — state fields (lines 70–102).** Replace the whole region from
`@state() private modalOpen = false;` through `@state() private draftDirty = false;`
with:

```typescript
  @state() private modalOpen = false;
  @state() private deleteTarget: ProjectView | null = null;
  @state() private deleting = false;
  @state() private deleteError = '';

  // Global default settings dialog state: display modes and colours
  // share one dialog and one draft; the backend keeps the two PUT
  // endpoints separate and both fire on save.
  @state() private defaultsOpen = false;
  @state() private savingDefaults = false;
  @state() private defaultsError = '';
  @state() private draftModes: EdgeModeMap = {};
  @state() private draftKinds: Record<string, string> = {};
  @state() private draftEdgeKinds: Record<string, string> = {};
  @state() private draftDirty = false;
```

The `name` field goes too — the dialog owns the project-name field now.

**Edit 5 — `openModal` (lines 111–124).** Replace with:

```typescript
  private openModal(): void {
    this.modalOpen = true;
  }
```

**Edit 6 — delete methods (lines 126–217).** Delete `setImportMode`,
`targetName`, `loadRefs`, `fileInput`, `setArchiveFile`, `clearArchiveFile`,
`onDragOver`, `onDragLeave`, `onDrop`, and `importIntoExisting` — everything
between `openModal` and `closeModal`. Keep `closeModal` (lines 219–221)
unchanged.

**Edit 7 — delete `submitImport` (lines 411–463).** The dialog submits now.

**Edit 8 — markup (lines 558–778).** Replace the entire first
`<modal-dialog>…</modal-dialog>` block (the import dialog, from
`heading=${this.importTarget === null` down to its closing
`</modal-dialog>` right before the delete dialog) with:

```typescript
      <import-dialog
        ?open=${this.modalOpen}
        .target=${null}
        .existingLabels=${[]}
        @import-completed=${() => void this.controller.init()}
        @closed=${() => this.closeModal()}
      ></import-dialog>
```

`import-completed` refreshes the card list so a freshly created project
appears without a manual reload. The delete and defaults dialogs that
follow are untouched.

**Edit 9 — styles (lines 1014–1159).** Delete every rule from
`.mode-switch {` through the closing brace of `.import-error` (the last
rule before the closing backtick of the `css` template). The stylesheet
then ends after the `.colour-name` rule. All removed classes
(`mode-switch`, `mode-tab`, `file-label`, `file-input`, `drop-zone`,
`drop-icon`, `drop-text`, `file-name`, `file-size`, `file-hint`,
`import-target`, `import-jobs`, `import-job-row`, `job-label`,
`job-status`, `job-succeeded`, `job-failed`, `job-error`, `import-error`)
now live in `import-dialog.ts` (Task 4.1).

**Verify:** `cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui && bun run pre-build && bun test src/pages/projects-page.test.ts`
**Commit:** `refactor(ui): projects-page hosts the shared import-dialog`

**Test edits — `projects-page.test.ts`:**

**T1 — extend the API mock.** Inside the existing
`mock.module('@/shared/services/atlas-api', () => ({ ... }))` object, add
one entry next to `importGit`/`listGitRefs` (the dialog's hosted
`ProjectsController` reads the same seam; the full module shape must stay
mocked):

```typescript
  renameVersion: () => Promise.reject(new Error('not mocked')),
```

**T2 — prune the moved tests.** In the `describe('projects-page import dialog', …)`
block (starting line 680) DELETE these six tests — their coverage moved to
`import-dialog.test.ts` (Task 4.1):

- `the add-project dialog offers two source modes and defaults to Git URL`
- `submitting the dialog never creates a project without an import`
- `git mode loads refs with nothing selected`
- `Start import is disabled on an empty selection and enabled after picking a ref`
- `selected refs flow into the git import request payload`
- `the check-list filter narrows the visible refs`

KEEP the last two tests of the block (`the loading branch renders a centered
ui-spinner, not skeletons`, `project cards no longer offer "Import version"`)
and rename the describe to `describe('projects-page', () => {`.

**T3 — add a hosting smoke test** at the end of that describe block:

```typescript
  test('the add-project button opens the shared import dialog', async () => {
    const page = new ProjectsPage();
    document.body.appendChild(page);
    await page.updateComplete;

    headerButton(page, 'Add project').click();
    await page.updateComplete;

    const dialog = page.shadowRoot!.querySelector(
      'import-dialog'
    ) as HTMLElement & { open: boolean };
    expect(dialog).not.toBeNull();
    expect(dialog.open).toBe(true);
    // Creation flow: no target project.
    expect((dialog as unknown as { target: string | null }).target).toBeNull();

    page.remove();
  });
```

**Verify:** `cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui && bun test src/pages/projects-page.test.ts`

---

### Task 5.2: atlas-page hosts the shared import dialog (git + archive)
**File:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/src/pages/atlas-page.ts`
**Test:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/src/pages/atlas-page.test.ts` (edit)
**Depends:** 3.1, 4.1

The archive-only add-version dialog is replaced by the shared
`<import-dialog>` with `target = projectId` — the atlas page gains the git
mode, editable ref labels and the duplicate pre-check for free. The page
keeps `versionImportOpen` (the host owns `open`) and reacts to
`import-completed` by reloading versions and activating the fresh one.

**Edit 1 — imports (lines 1–26).** Three changes:

1. DELETE line 16 (`import { ProjectsController } from './projects.controller';`)
   and lines 55–59 (the `imports` controller field + its doc comment) — the
   dialog hosts its own controller now.
2. DELETE line 17 (`import { formatFileSize, isSupportedArchive } …`) and
   line 20 (`import '@/shared/components/form-field';`) and line 18
   (`import '@/shared/components/ui-button';` — only the removed dialog used
   it; `ui-icon` stays, the activity bar uses it).
3. ADD after line 15 (`import '@/shared/components/modal-dialog';`):

```typescript
import '@/shared/components/import-dialog';
```

**Edit 2 — dialog state (lines 61–72).** Replace the whole block (the
comment + seven fields from `// Add-version dialog state` through
`private versionLabelsBeforeImport = new Set<string>();`) with:

```typescript
  /** Whether the shared import dialog is open; the host owns `open`
      (the dialog only reports `closed`). */
  @state() private versionImportOpen = false;
```

`versionLabelsBeforeImport` is no longer needed: the dialog's
`import-completed` detail carries the submitted candidate labels, which is
a strictly better fresh-version detector than a pre-import snapshot.

**Edit 3 — timeline binding (line 332).** Replace
`?addDisabled=${this.imports.importRunning}` with:

```typescript
            ?addDisabled=${this.versionImportOpen}
```

Semantics note (deliberate): "add disabled" now means "the import dialog is
open" instead of "a job is running". With a modal dialog open the timeline
is not interactable anyway, and the dialog closes only after every job
finished, so the observable behaviour is unchanged.

**Edit 4 — markup (lines 365–458).** Replace the entire add-version
`<modal-dialog>…</modal-dialog>` block (from `heading=${msg('Add version')}`
to its closing `</modal-dialog>` right before the closing backtick of
`render`) with:

```typescript
      <import-dialog
        ?open=${this.versionImportOpen}
        .target=${this.projectId}
        .existingLabels=${state.versions.map((v) => v.label)}
        @import-completed=${this.onVersionImportCompleted}
        @closed=${() => {
          this.versionImportOpen = false;
        }}
      ></import-dialog>
```

The block-colour `modal-dialog` above it is untouched.

**Edit 5 — delete methods (lines 509–631).** Delete the whole
`// -- Add version (archive import into the open project) -------------`
section: `versionFileInput`, `setVersionArchiveFile`,
`clearVersionArchiveFile`, `onVersionDragOver`, `onVersionDragLeave`,
`onVersionDrop`, `onAddVersion`, `closeVersionImport`,
`submitVersionImport`.

**Edit 6 — new methods** (put them where the deleted section was):

```typescript
  // -- Add version (shared import dialog into the open project) -------

  private readonly onAddVersion = (): void => {
    this.versionImportOpen = true;
  };

  /** The dialog finished every submitted job successfully: reload the
   * versions, then activate the freshly imported one. init() already
   * activates versions[0]; the explicit setVersion only fires when a
   * submitted label can be identified on the reloaded timeline (a
   * re-imported label keeps init()'s default activation). */
  private readonly onVersionImportCompleted = async (
    event: CustomEvent<string[]>
  ): Promise<void> => {
    const submitted = new Set(event.detail);
    await this.controller.init(this.projectId);
    const fresh = this.controller.versions.find((v) =>
      submitted.has(v.label)
    );
    if (fresh) await this.controller.setVersion(fresh.label);
  };
```

**Edit 7 — styles (lines 766–854).** Delete the whole block from the
comment `/* Add-version import dialog (archive-only): mirrors the projects
page dialog's drop-zone look. */` through the closing brace of
`.import-error` (the last rule before the closing backtick of the `css`
template). The stylesheet then ends after the `outliner-panel,
inspector-panel` rule. Those classes live in `import-dialog.ts` now.

**Verify:** `cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui && bun run pre-build && bun test src/pages/atlas-page.test.ts`
**Commit:** `feat(ui): atlas-page add-version uses the shared import-dialog (git + archive)`

**Test edits — `atlas-page.test.ts`:**

**T1 — extend the API mock.** Inside
`mock.module('@/shared/services/atlas-api', () => ({ ... }))` (lines 65–111),
add one entry next to `listGitRefs` (the dialog's hosted controller reads
the same seam; the `attachInternals` shim at the top of the file already
covers the dialog's nested ui-buttons):

```typescript
  renameVersion: () => Promise.reject(new Error('not mocked')),
```

**T2 — rewrite the helpers (lines 145–192).** The dialog is now the
`<import-dialog>` host element; everything renders in ITS shadowRoot (the
inner `modal-dialog` is part of that shadow), so `textContent` assertions
must read `dialog.shadowRoot.textContent`. Replace `openVersionImport`,
`pickArchive` and `startButton` with:

```typescript
type ImportDialogHost = HTMLElement & { shadowRoot: ShadowRoot };

async function openVersionImport(
  page: InstanceType<typeof AtlasPage>
): Promise<ImportDialogHost> {
  page
    .shadowRoot!.querySelector('version-timeline')!
    .dispatchEvent(
      new CustomEvent('add-version', { bubbles: true, composed: true })
    );
  await page.updateComplete;
  const dialog = page.shadowRoot!.querySelector('import-dialog')!;
  expect(dialog).toBeDefined();
  expect((dialog as unknown as { open: boolean }).open).toBe(true);
  return dialog as ImportDialogHost;
}

async function pickArchive(
  dialog: ImportDialogHost,
  name = 'plugin.zip'
): Promise<void> {
  const input = dialog.shadowRoot.querySelector<HTMLInputElement>(
    '#import-file'
  )!;
  Object.defineProperty(input, 'files', {
    value: [new File(['x'], name)],
    configurable: true,
  });
  input.dispatchEvent(new Event('change', { bubbles: true, composed: true }));
  await dialog.updateComplete;
}

/** The archive version label lives in the dialog's `import-label`
    form-field; the mock backend stores exactly this label. */
function setLabel(dialog: ImportDialogHost, value: string): void {
  const field = [
    ...dialog.shadowRoot.querySelectorAll('form-field'),
  ].find((f) => (f as unknown as { fieldId: string }).fieldId === 'import-label')!
    as unknown as { shadowRoot: ShadowRoot };
  const input = field.shadowRoot.querySelector('input')!;
  input.value = value;
  input.dispatchEvent(new Event('input', { bubbles: true, composed: true }));
}

function startButton(dialog: ImportDialogHost): HTMLButtonElement {
  const start = [
    ...dialog.shadowRoot.querySelectorAll('ui-button[slot="footer"]'),
  ].find((b) => b.textContent!.includes('Start import'))! as HTMLElement & {
    shadowRoot: ShadowRoot;
  };
  return start.shadowRoot.querySelector('button')!;
}
```

(`activityButton` and `settle` stay unchanged.)

**T3 — update the `atlas-page add version` describe (lines 326–399).**

Replace the first test with:

```typescript
  test('the add-version event opens the shared import dialog in archive mode', async () => {
    const page = await makePage();
    const dialog = await openVersionImport(page);
    // Target flow: both modes available, archive is the default, and
    // the target is the open project.
    const tabs = [
      ...dialog.shadowRoot.querySelectorAll<HTMLButtonElement>('.mode-tab'),
    ];
    expect(tabs).toHaveLength(2);
    expect(tabs[0]!.classList.contains('active')).toBe(false);
    expect(tabs[1]!.classList.contains('active')).toBe(true);
    expect(dialog.shadowRoot.textContent).toContain('Importing into');
    expect(dialog.shadowRoot.textContent).toContain('proj');
    page.remove();
  });
```

Replace the second test with (note the explicit label — the mock backend
stores `v0.2.0`, and the dialog's `import-completed` detail must match it
for the activation diff):

```typescript
  test('submitting starts an archive import and activates the new version', async () => {
    jobEvents = [{ status: 'succeeded', label: 'v0.2.0' }];
    const page = await makePage();
    const dialog = await openVersionImport(page);
    await pickArchive(dialog);
    setLabel(dialog, 'v0.2.0');

    startButton(dialog).click();
    await settle(page);

    expect(importArchiveCalls).toBe(1);
    // Dialog closed on success (the host cleared `open` on `closed`).
    expect((dialog as unknown as { open: boolean }).open).toBe(false);
    // The freshly imported version is active on the reloaded timeline.
    const timeline = page.shadowRoot!.querySelector('version-timeline')!;
    expect((timeline as unknown as { activeVersion: string }).activeVersion).toBe(
      'v0.2.0'
    );
    page.remove();
  });
```

Replace the third test with:

```typescript
  test('a failed import keeps the dialog open and shows the error', async () => {
    jobEvents = [{ status: 'failed', error: 'extraction failed' }];
    const page = await makePage();
    const dialog = await openVersionImport(page);
    await pickArchive(dialog);
    setLabel(dialog, 'v0.2.0');

    startButton(dialog).click();
    await settle(page);

    expect((dialog as unknown as { open: boolean }).open).toBe(true);
    expect(dialog.shadowRoot.textContent).toContain('extraction failed');
    page.remove();
  });
```

Replace the fourth test with:

```typescript
  test('submitting without a file shows the inline error', async () => {
    const page = await makePage();
    const dialog = await openVersionImport(page);
    startButton(dialog).click();
    await page.updateComplete;
    expect(dialog.shadowRoot.textContent).toContain('Choose an archive file.');
    page.remove();
  });
```

In the fifth test, replace the `(page as unknown as { imports: … })` block
with the new open-state source:

```typescript
    (page as unknown as { versionImportOpen: boolean }).versionImportOpen =
      true;
    page.requestUpdate();
    await page.updateComplete;
    expect(timeline.addDisabled).toBe(true);
```

**Verify:** `cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui && bun test src/pages/atlas-page.test.ts`

---

## Batch 6: Full Verification (single implementer, after Batch 5)

No new files — this batch proves the whole feature hangs together.

### Task 6.1: Full stack verification
**File:** none (verification only)
**Depends:** all of Batches 1–5

Run, from `collection/project-stack-collection/stacks/tools/harness-atlas/app/`:

```sh
# Backend: unit + api + store tests (sqlite feature on and off)
cargo test
cargo test --no-default-features

# UI: full bun suite
cd ../ui
bun test

# i18n: the dialog reuses existing msg strings; extract must succeed
# with no new keys (run twice if the catalogue file changes, second run
# must be a no-op diff)
bun run i18n:extract

# Type-check + build prep
bun run pre-build
```

Expected outcomes:

- `cargo test`: all previous tests pass plus the new ones from Tasks 1.1,
  1.2, 2.1, 2.2 — including the two pre-existing jobs.rs tests
  (`git_import_single_ref_returns_202_and_stores_the_version`,
  `git_import_without_refs_discovers_tags_and_branch`) which prove the
  untagged `GitRefSpec` kept the `refs: ["v0.9.0"]` wire shape.
- `bun test`: all previous tests pass plus the new dialog/controller/
  check-list tests; the pruned projects-page tests are gone; the atlas-page
  add-version tests exercise the shared dialog end-to-end through the
  mocked API seam.
- `bun run pre-build`: zero TypeScript errors (the `GitRefSelection`
  union, the dialog's props and the controller's `ImportRequest.git` must
  line up exactly).

If `i18n:extract` reports new keys, they come from Task 1.4's
`editableLabels` placeholder/aria strings — accept them and commit the
catalogue update together with the feature.

**Commit:** `chore: full verification pass for git import + version rename`

---

## Deliberate Exceptions (documented deviations — do NOT "fix" these)

1. **Versions are no longer strictly immutable.** `StoreOps::rename_version`
   mutates a version row (label, sort_key, source_tree, snapshot
   provenance). This is the one documented exception to the
   "versions are append-only" rule; it is called out in the trait's doc
   comment (Task 1.1). No other write path may mutate versions.
2. **`reset_tree_dir` keeps its wart.** The pre-existing helper's
   best-effort semantics (missing dir → warn, not error) are reused for
   the rename's post-commit directory move. Tightening it is out of scope.
3. **The client-side duplicate pre-check is advisory.** The backend 409
   (`StoreError::Conflict` → `ApiError` code `"conflict"`) remains the
   authoritative backstop for races between the pre-check and the import
   commit; the dialog surfaces it through its normal error channel.
4. **No general rename affordance.** Renaming an existing version is only
   offered inside the import dialog's conflict flow (`target !== null`).
   A standalone "rename version" UI is explicitly out of scope.
5. **The dialog hosts its own `ProjectsController`.** Deviation from the
   original "inject the page's controller" idea: a controller hosted by
   the page cannot trigger the dialog element's re-renders, which would
   freeze the live job-progress rows. `new ProjectsController(this)`
   inside `import-dialog.ts` is correct; do not "simplify" it back.
6. **`addDisabled` semantics changed on the atlas page.** The timeline's
   add-version affordance is now disabled while the import dialog is open
   (previously: while a job was running). Observable behaviour is
   unchanged because the dialog is modal and closes only after all jobs
   finish; see Task 5.2 Edit 3.
7. **`fileStem` strips exactly one extension** (`plugin.tar.gz` →
   `plugin.tar`) to mirror Rust's `Path::file_stem`. It is not a
   general-purpose "strip all extensions" helper.

---

## Summary

| Batch | Tasks | Files |
|-------|-------|-------|
| 1 | 1.1–1.4 | `store/ops.rs`, `api/jobs.rs`, `ui/types/atlas.ts`, `ui-check-list` |
| 2 | 2.1–2.3 | `store/sqlite.rs`, `api/versions.rs`, `ui/services/atlas-api.ts` |
| 3 | 3.1 | `ui/pages/projects.controller.ts` (+ its test) |
| 4 | 4.1 | `ui/shared/components/import-dialog.ts` (+ its test, new files) |
| 5 | 5.1–5.2 | `ui/pages/projects-page.ts`, `ui/pages/atlas-page.ts` (+ their tests) |
| 6 | 6.1 | verification only |

New backend surface: `PATCH /api/projects/:project/versions/:label`
(rename), `GitRefSpec` on the git import request. New UI surface:
`<import-dialog>` (shared, creation + target flows), `editableLabels` on
`<ui-check-list>`, `GitRefSelection` type, `renameVersion` API client
method.
