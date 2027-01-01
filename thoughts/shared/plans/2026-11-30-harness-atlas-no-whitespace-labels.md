# No Whitespace in Version Labels (git-url flow) Implementation Plan

**Goal:** Reject any Unicode whitespace in version labels in the git-url flow — backend (git import + version rename) and frontend (live validation in the import dialog) — while leaving the archive flow's spaced labels allowed.

**Architecture:** Small incremental diff on top of the fully-implemented git-import + version-rename feature. Backend: two validation guards (one per handler) returning `400 validation_error` with the message `version label \`X\` must not contain whitespace`. Frontend: one exported pure helper `hasWhitespace` (`/\s/u`), wired into the dialog's derived state (`startBlocked`, submit guards) and rendered as inline errors (shared paragraph for per-ref git labels — the established blank-label pattern; form-field `error` prop for the rename-existing field). One new i18n message.

**Design:** `thoughts/shared/designs/2026-11-30-harness-atlas-no-whitespace-labels-design.md`

**Previous plan (format template + deliberate exceptions, do NOT "fix" them):** `thoughts/shared/plans/2026-11-30-harness-atlas-git-import-and-version-rename.md`

---

## Resolved decisions (planner)

The design fixes WHAT; these are the HOW calls:

1. **Backend check placement (jobs.rs):** the whitespace check lives in the `import_git` resolution loop (jobs.rs lines 253-257), applied to every resolved label *after* `spec.label()?` — NOT inside `GitRefSpec::label()`. Reasons: (a) it covers both `Verbatim` and `Labeled` variants uniformly (verbatim labels come from git ref names, which cannot contain whitespace, so this is belt-and-braces, but uniform is simpler to reason about); (b) the error message can interpolate the offending label, which the design requires; (c) `label()` keeps its single responsibility (blank check). The check fires before any `start_git_import`, so a bad label still fails the whole request with zero jobs started.
2. **Backend check placement (versions.rs):** directly after the existing blank check (lines 92-95). The blank check already rejects all-whitespace labels (trim → empty), so the whitespace check only fires for labels with *interior* whitespace.
3. **Whitespace definition:** Rust `label.chars().any(char::is_whitespace)` (Unicode `White_Space`); TS `/\s/u.test(label)` (Unicode-aware `\s`). These agree closely enough for the paired validation.
4. **Frontend per-ref git labels:** the candidate label inputs live inside `ui-check-list` rows, NOT in `form-field`s — there is no per-row form-field to hang an `error` prop on. The established blank-label pattern (one shared `<p class="import-error">` paragraph below the check list, asserted via `dialog.shadowRoot.textContent`) is reused for whitespace. The form-field `error` prop IS used where a form-field exists: the rename-existing inline input.
5. **Rename-existing submit guard:** `submitRenameExisting` gets an early `return` (no error state) when the trimmed draft contains whitespace, mirroring the existing `if (this.hasConflicts) return; // the disabled button blocks clicks` pattern in `submit()` — the disabled Rename button is the primary guard.
6. **Archive flow:** explicitly OUT OF SCOPE. `archiveCandidate` is untouched; a test pins the deliberate exception (spaced archive label imports fine).
7. **i18n:** one new source literal, `msg('Version labels must not contain whitespace.')`, used in both frontend places. Workflow: `bun run i18n:extract` (lit-localize extract) then `bun run pre-build` (= `bun i18n:build && tsc`).

---

## Codebase facts (verified anchors)

All paths relative to `collection/project-stack-collection/stacks/tools/harness-atlas/`.

### Backend `app/src/api/jobs.rs` (1048 lines, all git bits `#[cfg(feature = "git-import")]`)
- `GitImportRequest` line 47; `GitRefSpec` untagged enum line 62 (`Verbatim(String)` / `Labeled { git_ref, label }`); `GitRefSpec::label()` lines 86-100 returns `Result<&str, ApiError>` with the blank check (`"a labeled ref must carry a non-empty \`label\`"`).
- `import_git` handler lines 220-266. Resolution loop (the edit target):
  ```rust
  // Resolve every (ref, label) pair BEFORE starting any job so a bad
  // entry fails the whole request instead of leaving a partial import.
  let mut selected = Vec::with_capacity(specs.len());
  for spec in &specs {
      let label = spec.label()?;
      selected.push((spec.git_ref().to_owned(), label.to_owned()));
  }
  ```
- Test module fixtures: `fixture_repo()`, `test_app()` → `(app, store, _jobs, _trees)`, `post_json(uri, json!)`, `body_json(response)`, `wait_until_terminal(&jobs, &id)`. Existing test to keep passing: `git_import_blank_labeled_label_is_a_validation_error` (line 966, ends line 988). New test slots in right after line 988.

### Backend `app/src/api/versions.rs` (478 lines, NOT feature-gated)
- `RenameVersionRequest` line 53 (`{ label: String }`). `rename_version` handler lines 87-102; blank check at lines 92-95:
  ```rust
  let new_label = payload.label.trim();
  if new_label.is_empty() {
      return Err(ApiError::validation_error("label must not be blank"));
  }
  ```
- Test helpers: `patch_json(uri, body)` line 351, `new_version(label)` fixture, `test_app()` → `(app, store, _trees)`, `get_json`. Existing test to keep passing: `rename_version_blank_label_is_a_validation_error` (line 401, ends ~line 425). New test slots in right after it.
- Error envelope: `{ "error": { "code", "message" } }`; `validation_error` → 400.

### Frontend `app/ui/src/features/import/import-dialog.ts` (865 lines)
- Exported pure helpers: `findLabelConflicts` (line 36), `fileStem` (line 58, ends line 63). New `hasWhitespace` goes right after `fileStem`.
- State: `refLabels` line 94; `renamingExisting`/`renameDraft`/`renameError`/`renaming` lines 105-108. `reset()` lines 120-138 (no new state needed).
- Derived getters: `gitLabelEntries` line 143, `blankGitLabels` line 152-156, `archiveCandidate` line 160 (UNTOUCHED), `conflicts` line 169, `startBlocked` line 188-193.
- `submitRenameExisting` line 288-311: computes `newLabel = this.renameDraft.trim()` (line 291), blank/unchanged no-op close at lines 294-297.
- `submit()` line 321: blank-git-labels guard at lines 340-343, `if (this.hasConflicts) return;` line 344.
- `renderGit()` line 547: check list lines 572-586; blank-label shared paragraph lines 587-591 (the pattern to mirror).
- `renderConflicts()` line 599: rename-existing block lines 627-659; the form-field at lines 631-640 has NO `error` prop yet; the Rename `ui-button` at lines 644-650 has no `?disabled`.
- Name field precedent for the error prop: `.error=${this.conflict ? this.error : ''}` (line 459 area). `form-field` renders `this.error` as `<p class="error" role="alert">` and hides `hint` while an error is set (`form-field.ts` lines 28-31, 328-333).

### Frontend test `app/ui/src/features/import/import-dialog.test.ts` (594 lines)
- Mock of `@/shared/services/atlas-api` registered BEFORE `await import('./import-dialog')` (line 156 destructure: `const { ImportDialog, fileStem, findLabelConflicts } = await import('./import-dialog');`).
- Helpers: `settle` (165), `makeDialog` (170), `formField(dialog, fieldId)` (184), `setField` (193), `startButton` (199), `checkList` (208), `pickFile` (216).
- Describes: `import-dialog helpers` (230), `import-dialog modes` (252), `import-dialog archive mode` (292), conflict pre-check block (ends line 449 with the failed-rename test), `import-dialog git mode` (451-594).
- Git-mode conventions: set `import-name` (creation flow) and `git-url` BEFORE clicking `Load refs` (disabled when empty); select refs via `checkList(dialog).shadowRoot.querySelector('input[type="checkbox"]')!.click()`; edit labels via `checkList(dialog).shadowRoot.querySelector('.row-label-input')`; light-DOM assertions read `dialog.shadowRoot.textContent`.

### i18n
- `app/ui/package.json`: `"i18n:extract": "lit-localize extract"`, `"i18n:build": "lit-localize build"`, `"pre-build": "bun i18n:build && tsc"`. New `msg()` literals must be extracted (`bun run i18n:extract`) and built (`bun run pre-build`) or `tsc` fails on the generated localization modules.

---

## Dependency Graph

```
Batch 1 (parallel): 1.1 (jobs.rs), 1.2 (versions.rs), 1.3 (import-dialog.ts + test)  [no deps — three disjoint files]
Batch 2 (serial):   2.1 (full-suite verification + i18n extract)                     [depends on all of Batch 1]
```

No task imports from another: the frontend helper is self-contained, and the backend guards share no code.

---

## Batch 1: Validation guards (parallel — 3 implementers)

### Task 1.1: Backend git-import whitespace guard
**File:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/src/api/jobs.rs`
**Test:** same file (`#[cfg(test)] mod tests`, feature-gated like its siblings)
**Depends:** none

TDD: add the test first, verify it fails, then add the guard.

**Test** — insert immediately after `git_import_blank_labeled_label_is_a_validation_error` (after line 988, before the `// -- Git refs listing (feature-gated) --` comment at line 990):

```rust
    #[cfg(feature = "git-import")]
    #[tokio::test]
    async fn git_import_spaced_custom_label_is_a_validation_error() {
        let (_repo_dir, repo) = fixture_repo();
        let (app, store, _jobs, _trees) = test_app();
        store.create_project("demo").await.expect("create project");

        let url = repo.to_str().expect("utf-8 repo path");
        let response = app
            .oneshot(post_json(
                "/api/projects/demo/imports/git",
                json!({
                    "url": url,
                    "refs": [{ "ref": "v0.9.0", "label": "v0.9.0 rc" }]
                }),
            ))
            .await
            .expect("response");
        assert_eq!(response.status(), StatusCode::BAD_REQUEST);

        let body = body_json(response).await;
        assert_eq!(body["error"]["code"], "validation_error");
        assert_eq!(
            body["error"]["message"],
            "version label `v0.9.0 rc` must not contain whitespace"
        );
        // No job was started, no version was stored.
        assert_eq!(store.list_versions("demo").await.unwrap().len(), 0);
    }
```

**Implementation** — replace the resolution loop (lines 251-257) with:

```rust
    // Resolve every (ref, label) pair BEFORE starting any job so a bad
    // entry fails the whole request instead of leaving a partial import.
    let mut selected = Vec::with_capacity(specs.len());
    for spec in &specs {
        let label = spec.label()?;
        if label.chars().any(char::is_whitespace) {
            return Err(ApiError::validation_error(format!(
                "version label `{label}` must not contain whitespace"
            )));
        }
        selected.push((spec.git_ref().to_owned(), label.to_owned()));
    }
```

Notes:
- The check runs on the *resolved* label (custom `Labeled` labels after trim; verbatim ref names, which git keeps whitespace-free — the uniform check is deliberate belt-and-braces).
- It fires before the `start_git_import` loop, so a bad label still fails the whole request with zero jobs started (same contract as the blank-label check).
- `format!` with inline `{label}` captures — matches the crate's edition-2021 style.
- Do NOT touch `GitRefSpec::label()`'s blank check or its message.

**Verify** (from `collection/project-stack-collection/stacks/tools/harness-atlas/`):
```sh
cargo test git_import_spaced_custom_label_is_a_validation_error
cargo test --no-default-features   # feature-gated code compiles out cleanly
```
**Commit:** `feat(api): reject whitespace in git import version labels`

---

### Task 1.2: Backend rename whitespace guard
**File:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/src/api/versions.rs`
**Test:** same file (`#[cfg(test)] mod tests`, NOT feature-gated — versions.rs has no gate)
**Depends:** none

**Test** — insert immediately after `rename_version_blank_label_is_a_validation_error` (the test starting at line 401; append after its closing brace, before the next item in the module):

```rust
    #[tokio::test]
    async fn rename_version_spaced_label_is_a_validation_error() {
        let (app, store, _trees) = test_app();
        store.create_project("demo").await.expect("create project");
        store
            .insert_version("demo", new_version("v1.0.0"))
            .await
            .expect("insert version");

        let response = app
            .clone()
            .oneshot(patch_json(
                "/api/projects/demo/versions/v1.0.0",
                serde_json::json!({ "label": "v1 0 0" }),
            ))
            .await
            .expect("response");
        assert_eq!(response.status(), StatusCode::BAD_REQUEST);

        let body = body_json(response).await;
        assert_eq!(body["error"]["code"], "validation_error");
        assert_eq!(
            body["error"]["message"],
            "version label `v1 0 0` must not contain whitespace"
        );

        // The version kept its original label.
        let versions = store.list_versions("demo").await.unwrap();
        assert_eq!(versions.len(), 1);
        assert_eq!(versions[0].label, "v1.0.0");
    }
```

**Implementation** — in `rename_version`, insert the whitespace check directly after the existing blank check (after line 95, before the `rename_version` store call at line 96):

```rust
    let new_label = payload.label.trim();
    if new_label.is_empty() {
        return Err(ApiError::validation_error("label must not be blank"));
    }
    if new_label.chars().any(char::is_whitespace) {
        return Err(ApiError::validation_error(format!(
            "version label `{new_label}` must not contain whitespace"
        )));
    }
```

Notes:
- The blank check already rejects all-whitespace labels (trim → empty); this guard only fires for interior whitespace.
- Also update the handler doc comment (lines 83-86) to mention whitespace: `...a blank label or a label containing whitespace is a validation error, ...`.

**Verify** (from `collection/project-stack-collection/stacks/tools/harness-atlas/`):
```sh
cargo test rename_version_spaced_label_is_a_validation_error
cargo test rename_version_blank_label_is_a_validation_error   # sibling unchanged
```
**Commit:** `feat(api): reject whitespace in renamed version labels`

---

### Task 1.3: Frontend live whitespace validation in the import dialog
**File:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/src/features/import/import-dialog.ts`
**Test:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/src/features/import/import-dialog.test.ts`
**Depends:** none

TDD: add all tests first, verify they fail, then implement.

#### Test edits (`import-dialog.test.ts`)

**1. Import the new helper** — line 156, extend the destructure:

```ts
const { ImportDialog, fileStem, findLabelConflicts, hasWhitespace } =
  await import('./import-dialog');
```

**2. Helper unit tests** — inside `describe('import-dialog helpers')` (after the `findLabelConflicts` test, before its closing brace at line 250):

```ts
  test('hasWhitespace flags any Unicode whitespace', () => {
    expect(hasWhitespace('v1')).toBe(false);
    expect(hasWhitespace('')).toBe(false);
    expect(hasWhitespace('v1 0')).toBe(true);
    expect(hasWhitespace('v1\t0')).toBe(true);
    expect(hasWhitespace('v1\n0')).toBe(true);
    expect(hasWhitespace('v1 0')).toBe(true); // NBSP
  });
```

**3. Git-mode tests** — inside `describe('import-dialog git mode')`, after the `'two refs renamed to the same label conflict until resolved'` test (before the describe's closing brace at line 594):

```ts
  test('a git label with whitespace blocks Start with an inline error', async () => {
    const dialog = await makeDialog({ target: null });

    setField(dialog, 'import-name', 'demo');
    await dialog.updateComplete;
    setField(dialog, 'git-url', 'https://example.com/plugin.git');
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

    // A label with an interior space: inline error + Start disabled.
    const labelInput = checkList(dialog).shadowRoot.querySelector<HTMLInputElement>(
      '.row-label-input'
    )!;
    labelInput.value = 'v0.1.0 rc';
    labelInput.dispatchEvent(new Event('input', { bubbles: true }));
    await dialog.updateComplete;
    expect(dialog.shadowRoot!.textContent).toContain(
      'Version labels must not contain whitespace.'
    );
    expect(startButton(dialog).disabled).toBe(true);

    // Removing the space re-enables Start.
    labelInput.value = 'v0.1.0-rc';
    labelInput.dispatchEvent(new Event('input', { bubbles: true }));
    await dialog.updateComplete;
    expect(startButton(dialog).disabled).toBe(false);

    dialog.remove();
  });
```

**4. Rename-existing test** — in the conflict pre-check describe, after `'a failed rename surfaces inline and keeps the conflict'` (before its closing brace at line 449):

```ts
  test('a rename draft with whitespace shows an inline error and blocks Rename', async () => {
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

    setField(dialog, 'rename-existing-label', 'v0.1.0 old');
    await dialog.updateComplete;
    expect(dialog.shadowRoot!.textContent).toContain(
      'Version labels must not contain whitespace.'
    );
    const rename = [
      ...dialog.shadowRoot!.querySelectorAll('ui-button'),
    ].find((b) => b.textContent!.trim() === 'Rename')! as HTMLElement & {
      shadowRoot: ShadowRoot;
    };
    expect(rename.shadowRoot.querySelector('button')!.disabled).toBe(true);
    expect(renameCalls).toEqual([]);

    // Fixing the draft clears the error and re-enables Rename.
    setField(dialog, 'rename-existing-label', 'v0.1.0-old');
    await dialog.updateComplete;
    expect(rename.shadowRoot.querySelector('button')!.disabled).toBe(false);

    dialog.remove();
  });
```

**5. Archive exception pin** — inside `describe('import-dialog archive mode')`, after its last test (before the describe's closing brace):

```ts
  test('a spaced archive label is still allowed (whitespace rule is git-flow only)', async () => {
    importArchiveCalls = 0;
    importArchiveLabel = undefined;
    const dialog = await makeDialog({ target: 'demo' });

    await pickFile(dialog, 'plugin.zip');
    setField(dialog, 'import-label', 'my version');
    await dialog.updateComplete;
    expect(startButton(dialog).disabled).toBe(false);

    startButton(dialog).click();
    await settle(dialog);
    expect(importArchiveCalls).toBe(1);
    expect(importArchiveLabel).toBe('my version');

    dialog.remove();
  });
```

#### Implementation edits (`import-dialog.ts`)

**1. New exported helper** — insert after `fileStem` (after line 63):

```ts
/** True when the label contains any Unicode whitespace. Pure helper,
    exported for tests. */
export function hasWhitespace(label: string): boolean {
  return /\s/u.test(label);
}
```

**2. New derived getter** — insert after `blankGitLabels` (after line 156):

```ts
  /** Selected refs whose label contains whitespace — a validation
      error (labels become URL path segments and directory names). */
  private get spacedGitLabels(): string[] {
    return this.gitLabelEntries
      .filter((entry) => hasWhitespace(entry.label))
      .map((entry) => entry.ref);
  }
```

**3. `startBlocked`** — extend (lines 188-193 become):

```ts
  private get startBlocked(): boolean {
    if (this.mode === 'git' && this.selectedRefs.size === 0) return true;
    if (this.blankGitLabels.length > 0) return true;
    if (this.spacedGitLabels.length > 0) return true;
    if (this.hasConflicts) return true;
    return false;
  }
```
(Update the doc comment above it: blank git labels **or labels containing whitespace** and unresolved conflicts.)

**4. `submit()` guard** — insert after the blank-git-labels guard (after line 343, before `if (this.hasConflicts) return;`):

```ts
    if (this.spacedGitLabels.length > 0) {
      this.error = msg('Version labels must not contain whitespace.');
      return;
    }
```

**5. `renderGit()` inline error** — insert after the blank-label paragraph (after line 591, inside the same `${this.gitRefs.length > 0 ? ... }` block):

```ts
            ${this.spacedGitLabels.length > 0
              ? html`<p class="import-error">
                  ${msg('Version labels must not contain whitespace.')}
                </p>`
              : ''}
```

**6. `submitRenameExisting()` guard** — after the blank/unchanged no-op block (after line 297, before `this.renameError = '';`):

```ts
    // A spaced label never reaches the API: the disabled Rename button
    // blocks clicks; this keeps programmatic invocations honest too.
    if (hasWhitespace(newLabel)) return;
```

**7. Rename-existing form-field error prop** — lines 631-640 become:

```ts
                <form-field
                  label=${msg(
                    str`Rename the existing version "${this.renamingExisting}"`
                  )}
                  fieldId="rename-existing-label"
                  .value=${this.renameDraft}
                  .error=${hasWhitespace(this.renameDraft.trim())
                    ? msg('Version labels must not contain whitespace.')
                    : ''}
                  @input=${(e: InputEvent) => {
                    this.renameDraft = (e.target as HTMLInputElement).value;
                  }}
                ></form-field>
```

**8. Disable Rename while invalid** — the Rename `ui-button` (lines 644-650) gains:

```ts
                <ui-button
                  size="sm"
                  ?loading=${this.renaming}
                  ?disabled=${hasWhitespace(this.renameDraft.trim())}
                  @click=${() => void this.submitRenameExisting()}
                >
                  ${msg('Rename')}
                </ui-button>
```

Notes:
- A blank draft keeps Rename enabled (blank/unchanged = no-op close — existing behavior, do not change).
- `form-field` renders `.error` as `<p class="error" role="alert">` and hides any hint while set — no other form-field changes needed.
- The archive path (`archiveCandidate`, archive label field, `submit()`'s archive branch) is untouched by design.

**Verify** (from `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/`):
```sh
bun test src/features/import/import-dialog.test.ts
bun run i18n:extract    # picks up the new msg literal
bun run pre-build       # i18n:build + tsc — must pass clean
```
**Commit:** `feat(ui): block whitespace in git version labels live in the import dialog`

---

## Batch 2: Full-suite verification (serial — 1 implementer)

### Task 2.1: Cross-cutting verification
**File:** none (verification only)
**Depends:** 1.1, 1.2, 1.3

Run everything from `collection/project-stack-collection/stacks/tools/harness-atlas/`:

```sh
cargo test                       # full backend suite (git-import enabled)
cargo test --no-default-features # feature-gated code compiles out cleanly
cd app/ui && bun test            # full frontend suite
cd app/ui && bun run i18n:extract && bun run pre-build
```

Checklist:
- [ ] New tests pass: `git_import_spaced_custom_label_is_a_validation_error`, `rename_version_spaced_label_is_a_validation_error`, the four new/extended dialog tests.
- [ ] Unchanged siblings still pass: `git_import_blank_labeled_label_is_a_validation_error`, `rename_version_blank_label_is_a_validation_error`, `'a cleared git label blocks Start with an inline error'`, `'rename-existing calls the rename endpoint and clears the conflict'`.
- [ ] `cargo test --no-default-features` green (the new jobs.rs test is `#[cfg(feature = "git-import")]`-gated; the versions.rs test is not gated and must pass there too).
- [ ] `bun run pre-build` green after `i18n:extract` (generated localization modules include the new message).

**Commit:** none (verification only; each Batch 1 task carries its own commit)

---

## Out of scope (do NOT do)

- Archive flow validation — spaced archive labels remain allowed (pinned by a test).
- Changing `GitRefSpec::label()`'s blank-check message or the existing error strings.
- Normalizing/trimming labels beyond the existing trim behavior.
- Per-row error rendering inside `ui-check-list` (no per-row error API exists; the shared-paragraph pattern is the established convention).
