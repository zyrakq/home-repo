# Harness-Atlas Compat Clarity Implementation Plan

**Goal:** Make the compat panel honest (no false positives) and self-explanatory (localized facet names, tooltips, chip labels, vacuous-facet rendering).

**Architecture:** Two halves. Backend: the Rust analyzer gains an `event` plugin facet (regex on `event.type === "…"` / `!==` comparisons), regex facets are restricted to code files (kills the `pickOne` markdown false positive), the compat check maps `events → event` components, adopts honest tools semantics (missing = existed in older host, gone from current), and serializes a new `referencedCount` field. The micode golden snapshot is regenerated. UI: the compat panel renders localized facet names with native `title` tooltips, verdict-badge tooltips, chip-group labels, a neutral "No references found" line for vacuous facets, a Notes heading; `ui-badge` gains a `title` passthrough; wire types gain `referencedCount`; Russian targets are filled.

**Design:** `thoughts/shared/designs/2026-12-26-harness-atlas-compat-clarity-design.md`

**Repo:** `/home/archuser/projects/home-repo/collection/project-stack-collection/stacks/tools/harness-atlas` (all paths below are relative to this root unless absolute).

**Verification commands:**
- Backend: `cargo test` from the harness-atlas repo root.
- UI: `bun test` and `bun run build` from `app/ui`.

---

## Decisions (gap-fills made by the planner)

- **Event facet regex:** `event\.type\s*(?:===|!==)\s*"([^"]+)"` — matches both `===` and `!==` comparisons, captures the string operand, ignores plain reads (`const t = event.type`) and assignments. Verified against the fixture's 12 comparison sites (unique events: `session.deleted`, `message.updated`, `session.error`).
- **Facet metadata:** kind `event`, icon `zap`, colour `teal` (both exist: `zap` in `ui-icon.ts` ICON_NAMES; `--kind-teal` in `theme-variables.css`), order 4 (right after `hook`), later facets shift +1.
- **Extension allowlist:** `["ts", "tsx", "js", "jsx", "mjs", "cjs"]`, applied inside `scan_regex` only (DirStem/Markdown/JsonFile/Entry passes untouched). Safe for: the host template's event regex (scans `.ts` schema files), the fixture's `tool:look_at` (`.ts` file), and the `command` facet (its regex has no capture group, so `scan_regex` emits nothing for it — the entry pass consumes it).
- **Honest tools semantics placement:** inside `check()`'s facet loop, keyed on `facet_key == "tools"`. Rename derivation (`derive_renames` / `derive_token_renames`) is reused unchanged — it already receives the (now honest) missing list.
- **`referencedCount` defensiveness:** UI treats an absent field as "unknown" (`undefined === 0` is false → renders the verdict badge as today), exactly as the design requires.
- **`ui-badge` title:** `@property({ reflect: true })` so the value lands on the host element's `title` attribute (Lit's accessor would otherwise swallow the native reflection). Native tooltip, matching the `ui-select` option.title precedent.
- **Golden regen mechanism:** the `#[ignore]`d `dump_scan` test prints the snapshot; its output is pasted into `docs/DEPS.md` (no env-var snapshot flag exists).
- **Commit split:** 3 conventional commits, each green (see Commit Plan).

---

## Dependency Graph

```
Batch 1 (parallel): 1.1 scanner.rs, 1.2 opencode_plugin.rs, 1.3 opencode.rs,
                    1.4 compat.rs, 1.5 app/api/compat.rs,
                    3.1 atlas.ts, 3.2 ui-badge.ts   [no deps]
Batch 2 (parallel): 2.1 golden regen (deps 1.1–1.3),
                    3.3 compat-panel.ts + test (deps 3.1, 3.2)
Batch 3:            4.1 i18n extract + fill (deps 3.3)
Final:              verification per commit plan
```

Backend (1.x, 2.1) and UI (3.x, 4.1) are independent tracks; batches may interleave.

---

## Batch 1: Foundation (parallel — 6 implementers)

### Task 1.1: Scanner — code-file extension allowlist for regex facets
**File:** `crates/analyzer/src/scanner.rs`
**Test:** in-file `#[cfg(test)] mod tests` (same file)
**Depends:** none

Add the allowlist constant and helper near the top of the file (after the imports, before `collect_files`), then filter in `scan_regex`.

Add (new code, place after the existing `use` items and module-header comment):

```rust
/// Extensions a `Pattern::Regex` facet scans: source-code files only,
/// so documentation and data files (markdown, JSON, SQL, …) cannot
/// produce false-positive components (e.g. a tool name extracted from
/// a markdown code example).
const CODE_FILE_EXTENSIONS: [&str; 6] = ["ts", "tsx", "js", "jsx", "mjs", "cjs"];

/// True when `rel` ends with a code-file extension (lowercase; source
/// trees use lowercase extensions).
fn is_code_file(rel: &str) -> bool {
    rel.rsplit_once('.').is_some_and(|(_, ext)| CODE_FILE_EXTENSIONS.contains(&ext))
}
```

In `fn scan_regex` (currently at line ~168), add the extension filter right after the `path_filter` check:

```rust
    for file in files {
        if !path_filter.is_empty() && !file.rel.contains(path_filter) {
            continue;
        }
        if !is_code_file(&file.rel) {
            continue;
        }
```

Also update `scan_regex`'s doc comment: after the sentence "A file is scanned when its tree-relative path contains the facet's `path_filter` (empty = every file)." append "Only code files (`.ts`/`.tsx`/`.js`/`.jsx`/`.mjs`/`.cjs`) are scanned, regardless of the filter."

Add to the test module (uses the existing `temp_root` / `write` helpers and `OPENCODE_PLUGIN` import already present in the test module):

```rust
    /// Regex facets scan code files only: the same `tool()` export in
    /// a markdown document must not become a component, while the one
    /// in a `.ts` file must (the micode fixture's `look_at` guard).
    #[test]
    fn scan_regex_skips_non_code_files() {
        let root = temp_root("extfilter");
        write(&root, "docs/guide.md", "export const pickOne = tool({});\n");
        write(
            &root,
            "src/tools/pick-one.ts",
            "export const pickOne = tool({});\n",
        );
        let snap = scan(&OPENCODE_PLUGIN, &root, "ext").unwrap();
        let _ = std::fs::remove_dir_all(&root);

        let tool = snap.component("tool:pickOne").expect("code-file tool");
        assert_eq!(tool.source_path, "src/tools/pick-one.ts");
    }
```

**Verify:** `cargo test scan_regex_skips_non_code_files` from the repo root (then the full `cargo test` before committing).
**Commit:** part of the backend commit (see Commit Plan).

---

### Task 1.2: Plugin template — new `event` facet
**File:** `crates/analyzer/src/templates/opencode_plugin.rs`
**Test:** in-file test module (same file)
**Depends:** none (1.4's compat mapping only needs the kind name, not this file)

Insert a new facet into `OPENCODE_PLUGIN.facets` between the `hook` facet (order 3) and the `command` facet, and renumber the later facets:

```rust
        Facet {
            kind: "event",
            icon: "zap",
            colour: "teal",
            order: 4,
            // Host bus event references: the string operand of an
            // `event.type === "…"` / `!==` comparison.
            pattern: Pattern::Regex {
                regex: r#"event\.type\s*(?:===|!==)\s*"([^"]+)""#,
                path_filter: "",
            },
            note: None,
        },
```

Then update the orders of the facets that follow: `command` 4 → **5**, `mcp` 5 → **6**, `rule` 6 → **7**, `skill` 7 → **8**.

Update the self-consistency test:

```rust
    #[test]
    fn template_is_self_consistent() {
        assert_eq!(OPENCODE_PLUGIN.id, "opencode-plugin");
        assert_eq!(OPENCODE_PLUGIN.facets.len(), 9);
        assert!(OPENCODE_PLUGIN.entry_facet().is_some());
        // orders are unique and dense 0..9
        let mut orders: Vec<u8> = OPENCODE_PLUGIN.facets.iter().map(|f| f.order).collect();
        orders.sort_unstable();
        assert_eq!(orders, (0..9).collect::<Vec<_>>());
    }
```

Add a regex test after `tool_export_regex_matches_typed_and_untyped_exports`:

```rust
    #[test]
    fn event_facet_regex_matches_type_comparisons() {
        let event = OPENCODE_PLUGIN
            .facets
            .iter()
            .find(|f| f.kind == "event")
            .expect("event facet");
        let Pattern::Regex { regex, .. } = event.pattern else {
            panic!("event facet must be a Regex pattern");
        };
        let re = regex::Regex::new(regex).expect("valid regex");
        // strict-equality comparison
        let caps = re
            .captures(r#"if (event.type === "session.deleted") {"#)
            .expect("matches === comparison");
        assert_eq!(&caps[1], "session.deleted");
        // strict-inequality comparison
        let caps = re
            .captures(r#"if (event.type !== "message.updated") return;"#)
            .expect("matches !== comparison");
        assert_eq!(&caps[1], "message.updated");
        // plain reads and assignments must not match
        assert!(re.captures(r#"const kind = event.type;"#).is_none());
        assert!(re.captures(r#"event.type = "session.idle""#).is_none());
    }
```

**Verify:** `cargo test -p analyzer template_is_self_consistent event_facet_regex` from the repo root.
**Commit:** part of the backend commit.

---

### Task 1.3: Kind metadata — `event` label/description
**File:** `crates/analyzer/src/opencode.rs`
**Test:** in-file test module (same file)
**Depends:** none (compiles independently; the `kinds()` derivation picks the facet up once 1.2 lands)

In `fn kind_meta` (line ~70), add an arm before the fallback:

```rust
        "event" => ("Event", "host bus event reference (event.type comparison)"),
```

Add to the test module:

```rust
    #[test]
    fn kinds_declare_the_event_kind() {
        let adapter = OpenCodeAdapter;
        let event = adapter
            .kinds()
            .into_iter()
            .find(|kind| kind.name == "event")
            .expect("event kind declared");
        assert_eq!(event.label, "Event");
        assert_eq!(event.description, "host bus event reference (event.type comparison)");
        assert_eq!(event.icon, "zap");
        assert_eq!(event.colour, "teal");
    }
```

(If the test module does not import `Adapter`, add `use crate::adapter::Adapter;` inside the test function or module — `kinds()` is a trait method.)

**Verify:** `cargo test -p analyzer kinds_declare_the_event_kind` from the repo root.
**Commit:** part of the backend commit.

---

### Task 1.4: Compat — honest tools semantics, `events → event`, `referencedCount`
**File:** `crates/analyzer/src/compat.rs`
**Test:** in-file test module (same file)
**Depends:** none (unit tests construct components directly)

Three changes:

**(a) `FacetCompat` gains the field** (after `renamed`):

```rust
    /// How many names the plugin references for this facet; 0 means
    /// the facet is vacuous for this plugin (nothing to compare).
    pub referenced_count: usize,
```

**(b) `referenced_names` maps events to the new kind** (line ~81):

```rust
        "events" => "event",
```

(was `"events" => "hook"`; update the function's doc comment accordingly: `` `tool:*` → tools, `event:*` → events, `config:*` → config ``).

**(c) Honest tools semantics in `check()`** — replace the `missing` computation (lines ~241–245) with:

```rust
        let referenced = referenced_names(plugin, facet_key);
        // Honest tools semantics: a plugin tool absent from the host
        // is a NEW tool (defining tools is the point of a plugin), not
        // a missing host name. A tool name counts as missing only when
        // it existed in the adjacent older host surface and is gone
        // from the current one (a broken extension). Without an older
        // surface the tools facet is always Full; collisions stay info
        // notes.
        let missing: Vec<String> = if facet_key == "tools" {
            match older {
                Some(older) => referenced
                    .iter()
                    .filter(|n| older.tools.contains(n) && !host_names.contains(n))
                    .cloned()
                    .collect(),
                None => Vec::new(),
            }
        } else {
            referenced
                .iter()
                .filter(|n| !host_names.contains(n))
                .cloned()
                .collect()
        };
```

Everything below (collision notes, `derive_renames`, `missing.retain`, verdict) stays as-is. Extend the `FacetCompat` construction:

```rust
        facets.push(FacetCompat {
            facet: facet_key.to_string(),
            verdict,
            missing,
            renamed,
            referenced_count: referenced.len(),
        });
```

**Test changes** (test module):

1. In `removed_hooks_without_successor_are_incompatible`: the plugin components become `component("event", "question.replied")` and `component("event", "question.asked")` (were `"hook"`); assertions unchanged.
2. In `event_rename_yields_partial`: `component("event", "session.permissions.updated")` (was `"hook"`); add `assert_eq!(events.referenced_count, 1);`.
3. In `all_names_present_is_full`: `component("event", "session.idle")` (was `"hook"`); add inside the facets loop `assert_eq!(f.referenced_count, if f.facet == "events" { 1 } else { 0 });`.
4. In `tool_rename_via_token_subset_yields_partial`: add `assert_eq!(tools.referenced_count, 1);`.
5. Replace `no_older_surface_stays_incompatible` with two tests:

```rust
    /// Honest tools semantics: without an older surface there is no
    /// lifecycle evidence, so a plugin-only tool is new, not missing —
    /// the tools facet (and the report) is Full.
    #[test]
    fn no_older_surface_tools_are_full() {
        let host = surface("v2.0.0", &["read"], &[]);
        let plugin = plugin_snapshot(vec![component("tool", "missing_tool")]);

        let report = check(&plugin, &host, None, None);

        assert_eq!(report.verdict, Verdict::Full);
        let tools = facet(&report, "tools");
        assert!(tools.missing.is_empty());
        assert!(tools.renamed.is_empty());
        assert_eq!(tools.verdict, Verdict::Full);
        assert_eq!(tools.referenced_count, 1);
    }

    /// A tool name that existed in the adjacent older host surface and
    /// is gone from the current one is a broken extension: missing,
    /// Incompatible (no successor in this fixture).
    #[test]
    fn tool_removed_from_current_host_is_missing_with_older_surface() {
        let older = surface("v2.3.0", &["read", "experimental_image_generate"], &[]);
        let newer = surface("v2.6.7", &["read"], &[]);
        let plugin = plugin_snapshot(vec![component("tool", "experimental_image_generate")]);

        let report = check(&plugin, &newer, Some(&older), None);

        let tools = facet(&report, "tools");
        assert_eq!(tools.missing, vec!["experimental_image_generate".to_string()]);
        assert_eq!(tools.verdict, Verdict::Incompatible);
        assert_eq!(tools.referenced_count, 1);
    }

    /// A brand-new plugin tool is never missing, even with an older
    /// surface present.
    #[test]
    fn new_plugin_tool_is_not_missing() {
        let older = surface("v2.3.0", &["read"], &[]);
        let newer = surface("v2.6.7", &["read"], &[]);
        let plugin = plugin_snapshot(vec![component("tool", "my_new_tool")]);

        let report = check(&plugin, &newer, Some(&older), None);

        assert_eq!(report.verdict, Verdict::Full);
        assert!(facet(&report, "tools").missing.is_empty());
    }
```

6. New serialization test (serde_json is a regular dependency of the crate):

```rust
    /// The UI distinguishes "everything matches" from "nothing to
    /// compare" via the camelCase `referencedCount` wire field.
    #[test]
    fn facet_compat_serializes_referenced_count_camel_case() {
        let host = surface("v2.6.7", &["read"], &["session.idle"]);
        let plugin = plugin_snapshot(vec![component("event", "session.idle")]);

        let report = check(&plugin, &host, None, None);
        let json = serde_json::to_value(&report).expect("serialize");

        let facets = json["facets"].as_array().expect("facets array");
        let events = facets
            .iter()
            .find(|f| f["facet"] == "events")
            .expect("events facet");
        assert_eq!(events["referencedCount"], 1);
        let tools = facets
            .iter()
            .find(|f| f["facet"] == "tools")
            .expect("tools facet");
        assert_eq!(tools["referencedCount"], 0);
    }
```

Note: `tool_collision_is_note_only` and `compat_reports_a_rename_against_the_adjacent_older_surface` (app crate) keep passing — the collision path and the rename path are unchanged.

**Verify:** `cargo test -p analyzer compat` from the repo root.
**Commit:** part of the backend commit.

---

### Task 3.1: Wire types — `referencedCount`
**File:** `app/ui/src/shared/types/atlas.ts`
**Test:** none (type-only change; covered by 3.3's tests)
**Depends:** none

In `interface FacetCompat` (line ~379), add after `renamed`:

```typescript
  /** How many names the plugin references for this facet; 0 means the
      facet is vacuous for this plugin (nothing to compare). */
  referencedCount: number;
```

**Verify:** `bun run build` from `app/ui` (type-checks via `pre-build` → `tsc`).
**Commit:** part of the UI-foundation commit.

---

### Task 3.2: `ui-badge` — optional `title` passthrough
**File:** `app/ui/src/shared/components/ui-badge.ts`
**Test:** `app/ui/src/shared/components/ui-badge.test.ts` (new file)
**Depends:** none

Add to `UiBadge` (after the `variant` property):

```typescript
  /** Optional native tooltip; reflected to the host element's `title`
      attribute (the codebase's tooltip idiom). */
  @property({ reflect: true }) title: string | undefined;
```

New test file:

```typescript
// app/ui/src/shared/components/ui-badge.test.ts
//
// bun tests for the badge's title passthrough. Uses the shared
// happy-dom shim; verifies the title property reflects to the host
// attribute and is absent when unset.

import { installDom } from '@/testing/dom';
import { describe, expect, test } from 'bun:test';

installDom();

const { UiBadge } = await import('./ui-badge');

describe('ui-badge', () => {
  test('reflects the title property to the host title attribute', async () => {
    const badge = new UiBadge();
    badge.title = 'why this verdict';
    document.body.appendChild(badge);
    await badge.updateComplete;
    expect(badge.getAttribute('title')).toBe('why this verdict');
    badge.remove();
  });

  test('omits the title attribute when no title is set', async () => {
    const badge = new UiBadge();
    document.body.appendChild(badge);
    await badge.updateComplete;
    expect(badge.hasAttribute('title')).toBe(false);
    badge.remove();
  });
});
```

**Verify:** `bun test ./src/shared/components/ui-badge.test.ts` from `app/ui`.
**Commit:** part of the UI-foundation commit.

### Task 1.5: App-crate compat test — align with honest tools semantics
**File:** `app/src/api/compat.rs`
**Test:** in-file `#[cfg(test)] mod tests` (same file)
**Depends:** 1.4 (the semantics change it asserts against)

The test `compat_without_older_tag_reports_hard_missing_names` (line ~415) seeds a plugin tool `experimental_image_generate` with no older host surface and asserts `incompatible` — under the honest tools semantics this is now **Full** (a plugin-only tool is new, not missing). Update it:

```rust
    #[tokio::test]
    async fn compat_without_older_tag_reports_full_tools() {
        let (app, store, _trees) = test_app();
        seed_version(&store, "v2.6.7", "experimental_image_generate").await;
        store
            .upsert_host_surface(
                "demo",
                &HostSurfaceData {
                    tag: "v2.6.7".to_string(),
                    tools: vec!["read".to_string()],
                    events: vec![],
                    config: vec![],
                    conditional_tools: vec![],
                    browser_tools: vec![],
                },
            )
            .await
            .expect("upsert host surface");

        let response = app
            .oneshot(get_json(
                "/api/projects/demo/compat?version=v2.6.7&tag=v2.6.7",
            ))
            .await
            .expect("response");
        assert_eq!(response.status(), StatusCode::OK);

        let body = body_json(response).await;
        assert_eq!(body["verdict"], "full");

        let facets = body["facets"].as_array().expect("facets array");
        let tools = facets
            .iter()
            .find(|facet| facet["facet"] == "tools")
            .expect("tools facet");
        assert_eq!(tools["missing"].as_array().expect("missing array").len(), 0);
        assert_eq!(tools["renamed"].as_array().expect("renamed array").len(), 0);
        assert_eq!(tools["referencedCount"], 1);
    }
```

The sibling test `compat_reports_a_rename_against_the_adjacent_older_surface` keeps passing unchanged (older surface present; the rename path is untouched).

**Verify:** `cargo test -p app compat_without_older_tag` from the repo root.
**Commit:** part of the backend commit.

---

## Batch 2: Integration (parallel — 2 implementers)

### Task 2.1: Golden snapshot regeneration
**Files:** `docs/DEPS.md` (only file edited; the dump comes from the existing `#[ignore]`d test)
**Depends:** 1.1, 1.2, 1.3 (the scan must include the event facet and the extension filter)

Steps (from the harness-atlas repo root):

1. Run `cargo test dump_scan -- --ignored --nocapture` and capture stdout.
2. Replace the component/edge lines in `docs/DEPS.md` with the dump output (the file's strict line format is `component <kind> <name>` / `edge <from> <to> <kind> <confidence> [file:line]`, sorted; comments are ignored by the parser).
3. Update the header comment's kinds list to `# Kinds: entry, tool, agent, event, hook, command, mcp.` (cosmetic; the parser ignores comments).
4. Run the full `cargo test` — `golden_scan_matches_deps_reference` must pass.

**Expected diff (verify each item, do not hand-edit beyond what the dump shows):**
- **Added** three event components, sorted between the `entry` and `hook` component lines:
  - `component event message.updated`
  - `component event session.deleted`
  - `component event session.error`
- **Removed** the false positive `component tool pickOne` (was extracted from `.mindmodel/` markdown; now filtered by the extension allowlist).
- **Unchanged:** all agent/command/entry/hook/mcp/tool lines except `pickOne`, and all `edge` lines (the event facet emits no edges; `look_at` survives the filter).

If the dump shows anything else (e.g. a lost `tool:look_at` or unexpected new components), STOP and investigate before committing — that would mean the extension allowlist is wrong.

**Verify:** `cargo test` from the repo root.
**Commit:** part of the backend commit.

---

### Task 3.3: Compat panel — presentation changes
**Files:** `app/ui/src/features/versions/components/compat-panel.ts` + `app/ui/src/features/versions/components/compat-panel.test.ts`
**Depends:** 3.1, 3.2

**(a) `compat-panel.ts` — add three label/hint helpers** after `verdictLabel` (line ~75):

```typescript
/** Localized display name for a facet key; unknown keys fall back to
    the raw key (graceful for future backend facets). */
function facetLabel(facet: string): string {
  switch (facet) {
    case 'tools':
      return msg('Tools');
    case 'events':
      return msg('Events');
    case 'config':
      return msg('Config');
    case 'conditionalTools':
      return msg('Conditional tools');
    case 'browserTools':
      return msg('Browser tools');
    default:
      return facet;
  }
}

/** Tooltip explaining what a facet compares (native `title`); unknown
    keys get no tooltip. */
function facetHint(facet: string): string | undefined {
  switch (facet) {
    case 'tools':
      return msg(
        'Tool names the plugin declares. Only names that existed in the adjacent older host tag and are gone from the current one are flagged.'
      );
    case 'events':
      return msg(
        'Bus events the plugin compares against event.type; each must exist in the host.'
      );
    case 'config':
      return msg('Config keys the plugin reads from the host.');
    case 'conditionalTools':
      return msg('Conditionally available host tools the plugin relies on.');
    case 'browserTools':
      return msg('Host browser tools the plugin relies on.');
    default:
      return undefined;
  }
}

/** Tooltip explaining a verdict (shared by the overall and per-facet
    badges). */
function verdictHint(verdict: CompatVerdict): string {
  switch (verdict) {
    case 'full':
      return msg('Every referenced name exists in the host.');
    case 'partial':
      return msg(
        'Missing names are renames of names from the adjacent older host tag.'
      );
    case 'incompatible':
      return msg('Missing names with no rename successor in the host.');
  }
}
```

**(b) Overall verdict badge gets a tooltip** — in `renderHeaderMiddle`, change the badge to:

```typescript
      <ui-badge
        variant=${verdictVariant(report.verdict)}
        title=${verdictHint(report.verdict)}
        >${verdictLabel(report.verdict)}</ui-badge
      >
```

**(c) Notes heading** — in `renderBody`, wrap the notes block:

```typescript
      ${report.notes.length > 0
        ? html`
            <p class="notes-heading">${msg('Notes')}</p>
            <ul class="notes">
              ${report.notes.map(
                (note) => html`<li class="note">${note}</li>`
              )}
            </ul>
          `
        : nothing}
```

**(d) Replace `renderFacet` entirely:**

```typescript
  /** One facet row: localized name with tooltip, verdict chip (or the
      vacuous "no references" line when nothing is referenced), missing
      components as red chips under a label, and renames as
      `from → to` arrows under a label. A missing `referencedCount`
      (defensive; UI and backend ship together) counts as "unknown"
      and renders the verdict badge as before. */
  private renderFacet(facet: CompatReport['facets'][number]) {
    const vacuous = facet.referencedCount === 0;
    return html`
      <li class="facet">
        <span class="facet-name" title=${facetHint(facet.facet)}
          >${facetLabel(facet.facet)}</span
        >
        ${vacuous
          ? html`<ui-badge variant="neutral"
              >${msg('No references found')}</ui-badge
            >`
          : html`<ui-badge
              variant=${verdictVariant(facet.verdict)}
              title=${verdictHint(facet.verdict)}
              >${verdictLabel(facet.verdict)}</ui-badge
            >`}
        ${facet.missing.length > 0
          ? html`
              <span class="missing">
                <span class="group-label"
                  >${msg('Missing from host:')}</span
                >
                ${facet.missing.map(
                  (name) =>
                    html`<ui-badge variant="error">${name}</ui-badge>`
                )}
              </span>
            `
          : nothing}
        ${facet.renamed.length > 0
          ? html`
              <span class="renamed">
                <span class="group-label">${msg('Renamed:')}</span>
                ${facet.renamed.map(
                  (rename) => html`
                    <span class="rename">
                      <span class="from">${rename.from}</span>
                      <span class="arrow">→</span>
                      <span class="to">${rename.to}</span>
                      <ui-badge variant="info"
                        >${renameReasonLabel(rename.reason)}</ui-badge
                      >
                    </span>
                  `
                )}
              </span>
            `
          : nothing}
      </li>
    `;
  }
```

**(e) Styles** — in `static styles`, add after the `.missing` rule:

```typescript
    .group-label {
      color: var(--theme-color-text-muted);
    }
    .renamed {
      display: flex;
      gap: 0.25rem;
      flex-wrap: wrap;
    }
    .notes-heading {
      margin: 0.625rem 0 0.25rem;
      color: var(--theme-color-text-secondary);
      font-weight: 600;
    }
```

and change the `.notes` rule's margin from `0.625rem 0 0` to `0.25rem 0 0` (the heading now carries the top spacing).

**(f) `compat-panel.test.ts` — update the fixture and add tests.**

Replace the `partialReport` fixture with (adds `referencedCount` and a vacuous facet):

```typescript
/** A partial report mirroring the backend's camelCase wire shape. */
const partialReport = {
  verdict: 'partial',
  sdkRange: '^2.0.27 || ^0.0.0-dev',
  facets: [
    {
      facet: 'tools',
      verdict: 'partial',
      referencedCount: 2,
      missing: ['bash'],
      renamed: [
        {
          from: 'experimental_image_generate',
          to: 'generate_image',
          reason: 'nameSimilarity',
        },
      ],
    },
    {
      facet: 'events',
      verdict: 'full',
      referencedCount: 1,
      missing: [],
      renamed: [],
    },
    {
      facet: 'config',
      verdict: 'full',
      referencedCount: 0,
      missing: [],
      renamed: [],
    },
  ],
  notes: ['tool `read` is declared by both the plugin and the host'],
};
```

Existing assertions keep passing ('Partial', 'bash', 'similar name' badge texts; rename from/to; note text; sdk range). Add these tests inside `describe('compat-panel', ...)` after the 'renders the verdict badge…' test:

```typescript
  test('renders localized facet names with tooltips', async () => {
    const panel = await mount({});
    await flush();
    const names = Array.from(
      panel.shadowRoot!.querySelectorAll('.facet-name')
    );
    const texts = names.map((name) => name.textContent?.trim());
    expect(texts).toContain('Tools');
    expect(texts).toContain('Events');
    const events = names.find(
      (name) => name.textContent?.trim() === 'Events'
    )!;
    expect(events.getAttribute('title')).toBe(
      'Bus events the plugin compares against event.type; each must exist in the host.'
    );
    panel.remove();
  });

  test('verdict badges carry tooltip titles', async () => {
    const panel = await mount({});
    await flush();
    const badges = Array.from(panel.shadowRoot!.querySelectorAll('ui-badge'));
    const partial = badges.find(
      (badge) => badge.textContent?.trim() === 'Partial'
    )!;
    expect(partial.getAttribute('title')).toBe(
      'Missing names are renames of names from the adjacent older host tag.'
    );
    panel.remove();
  });

  test('vacuous facets render a neutral no-references line', async () => {
    const panel = await mount({});
    await flush();
    const texts = Array.from(
      panel.shadowRoot!.querySelectorAll('ui-badge')
    ).map((badge) => badge.textContent?.trim());
    expect(texts).toContain('No references found');
    // The vacuous config facet renders no verdict badge: exactly one
    // 'Full' (the events facet) plus the overall 'Partial'.
    expect(texts.filter((text) => text === 'Full').length).toBe(1);
    panel.remove();
  });

  test('a missing referencedCount still renders the verdict badge', async () => {
    nextCompat = async () => ({
      ...partialReport,
      facets: partialReport.facets.map(
        ({ referencedCount: _drop, ...rest }) => rest
      ),
    });
    const panel = await mount({});
    await flush();
    const texts = Array.from(
      panel.shadowRoot!.querySelectorAll('ui-badge')
    ).map((badge) => badge.textContent?.trim());
    expect(texts).toContain('Full');
    expect(texts).not.toContain('No references found');
    panel.remove();
  });

  test('chip groups carry labels and notes have a heading', async () => {
    const panel = await mount({});
    await flush();
    const labels = Array.from(
      panel.shadowRoot!.querySelectorAll('.group-label')
    ).map((label) => label.textContent?.trim());
    expect(labels).toContain('Missing from host:');
    expect(labels).toContain('Renamed:');
    const heading = panel.shadowRoot!.querySelector('.notes-heading');
    expect(heading!.textContent?.trim()).toBe('Notes');
    panel.remove();
  });
```

(Under bun tests `msg()` returns the source string, matching the existing English-text assertions.)

**Verify:** `bun test ./src/features/versions/components/compat-panel.test.ts` then full `bun test` and `bun run build` from `app/ui`.
**Commit:** part of the compat-panel commit.

---

## Batch 3: i18n

### Task 4.1: Extract and fill Russian targets
**File:** `app/ui/xliff/ru.xlf` (regenerated by the extract step)
**Depends:** 3.3

Steps (from `app/ui`):

1. `bun i18n:extract` — regenerates `xliff/*.xlf`; every `msg()` string added in 3.3 appears as a new `<trans-unit>` with an empty (or absent) `<target>` in `ru.xlf`.
2. Fill each new `<target>` in `app/ui/xliff/ru.xlf` with the Russian translation below, keyed by the English `<source>`:

| Source (English) | Target (Russian) |
| --- | --- |
| `Tools` | `Инструменты` |
| `Events` | `События` |
| `Config` | `Конфигурация` |
| `Conditional tools` | `Условные инструменты` |
| `Browser tools` | `Инструменты браузера` |
| `Tool names the plugin declares. Only names that existed in the adjacent older host tag and are gone from the current one are flagged.` | `Имена инструментов, объявленные плагином. Помечаются только имена, существовавшие в соседнем более старом теге хоста и исчезнувшие из текущего.` |
| `Bus events the plugin compares against event.type; each must exist in the host.` | `События шины, которые плагин сравнивает с event.type; каждое должно существовать в хосте.` |
| `Config keys the plugin reads from the host.` | `Ключи конфигурации, которые плагин читает из хоста.` |
| `Conditionally available host tools the plugin relies on.` | `Условно доступные инструменты хоста, на которые полагается плагин.` |
| `Host browser tools the plugin relies on.` | `Инструменты браузера хоста, на которые полагается плагин.` |
| `Every referenced name exists in the host.` | `Каждое используемое имя существует в хосте.` |
| `Missing names are renames of names from the adjacent older host tag.` | `Отсутствующие имена — переименования имён из соседнего более старого тега хоста.` |
| `Missing names with no rename successor in the host.` | `Отсутствующие имена без преемника в хосте.` |
| `Missing from host:` | `Отсутствует в хосте:` |
| `Renamed:` | `Переименовано:` |
| `No references found` | `Ссылки не найдены` |
| `Notes` | `Примечания` |

3. Also fill the pre-existing empty target for `Designate a host project to check compatibility.` (trans-unit `sebfc5264d683f82c`, around line 667 of the current file): `Укажите хост-проект для проверки совместимости.`
4. `bun run build` — the `pre-build` script runs `i18n:build`, regenerating `src/generated/locales`; the build must finish with **no missing-translation warnings**.

**Verify:** `bun run build` from `app/ui` (green, no i18n warnings).
**Commit:** part of the compat-panel commit.

---

## Commit Plan (3 commits, each green, no pushes)

1. **`feat(analyzer): honest compat semantics, event facet, code-file regex filter`**
   Files: `crates/analyzer/src/scanner.rs`, `crates/analyzer/src/templates/opencode_plugin.rs`, `crates/analyzer/src/opencode.rs`, `crates/analyzer/src/compat.rs`, `docs/DEPS.md`.
   Green check: `cargo test` from the repo root (includes the regenerated golden).
2. **`feat(ui): badge title passthrough and referencedCount wire type`**
   Files: `app/ui/src/shared/types/atlas.ts`, `app/ui/src/shared/components/ui-badge.ts`, `app/ui/src/shared/components/ui-badge.test.ts`.
   Green check: `bun test` + `bun run build` from `app/ui` (the panel does not use the new field yet, so tests stay green).
3. **`feat(ui): self-explanatory compat panel (labels, tooltips, vacuous facets)`**
   Files: `app/ui/src/features/versions/components/compat-panel.ts`, `compat-panel.test.ts`, `app/ui/xliff/ru.xlf`, `app/ui/src/generated/locales/*` (build output committed per repo convention — check `git status` for what the build regenerates and include it).
   Green check: `bun test` + `bun run build` from `app/ui`.

---

## Risks and mitigations

- **Extension-filter blast radius:** the allowlist could drop a legitimate regex-facet component. Mitigations: the new scanner test asserts the `.ts` tool still extracts; the golden test asserts `tool:look_at` survives and `pickOne` disappears; the host template's regex facets scan `.ts` schema files only. If the golden dump shows unexpected losses, revisit the allowlist before committing.
- **Golden diff larger than expected:** the dump is authoritative — paste it verbatim; never hand-edit component/edge lines. Only the header comment may be edited by hand.
- **`ui-badge` title reflection:** Lit's reactive-property accessor overrides the native `title` accessor, so plain `@property()` would NOT reflect; `reflect: true` is required. Covered by the new badge test.
- **Facet order renumbering:** adding the `event` facet at order 4 shifts `command`/`mcp`/`rule`/`skill` to 5–8; the self-consistency test (dense `0..9`) catches mistakes.
- **Existing tests that encoded the old (false) semantics:** `no_older_surface_stays_incompatible` is replaced (not deleted) by `no_older_surface_tools_are_full`; the two hook-based events tests switch to `event` components; the app-crate endpoint test is updated by Task 1.5.
- **i18n id churn:** `bun i18n:extract` may renumber trans-unit ids; fill targets by matching `<source>` text, not by id.
