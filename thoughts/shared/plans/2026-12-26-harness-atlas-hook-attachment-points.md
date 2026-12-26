# Hook Attachment Points Implementation Plan

**Goal:** Replace the dishonest hooks capture (file stems under `hooks/`) with
real attachment-point capture on both sides — plugin `.hook("<name>")` calls
vs host `<Domain>Hooks` interface members — and compare them in the compat
panel, removing the three dead host facets end-to-end.

**Architecture:** The analyzer keeps its declarative-template shape. Two
small, generic scanner capabilities are added (named-group `domain`/`name`
composition in `scan_regex`; a new `Pattern::InterfaceMembers` variant with
balanced-block member extraction). `HostSurfaceData` swaps its three dead
lists for one `hooks` list (migration 0012). Compat gains a `hooks` facet
mapping; the UI renders three sections with new labels and i18n.

**Design:** `thoughts/shared/designs/2026-12-26-harness-atlas-hook-attachment-points-design.md`

**Repo:** `/home/archuser/projects/home-repo/collection/project-stack-collection/stacks/tools/harness-atlas`
(master `3d0f420`, clean, 66 ahead of origin — **NEVER push**).

---

## Design-vs-code discrepancies found during planning

The design is the semantic authority; the following implementation decisions
fill gaps the design leaves open (all verified against current code):

1. **Plugin domain derivation needs a scanner extension.** `scan_regex`
   (`crates/analyzer/src/scanner.rs:182-235`) uses capture group 1 as the
   component name; a single regex cannot capture `session.prompt` across the
   `.hook("` separator (Rust `regex` has no lookbehind). **Decision:** add a
   generic named-group convention to `scan_regex` — if the pattern declares a
   named group `name`, that group is the point name; if it also declares
   `domain`, the component name becomes `<domain>.<name>`. Template-data-only,
   harness-agnostic, backward compatible (no existing facet uses named groups
   except `block`).
2. **Host member capture needs a new Pattern variant.** A per-line regex over
   `packages/plugin/src/effect/*.ts` would false-positive on sibling
   interfaces (`SessionPrompt`, `SessionRequest`, … in the same files —
   verified in `app/data/trees/opencode/v2.6.7`). **Decision:** new
   `Pattern::InterfaceMembers { path_filter, suffix }` variant: anchor
   `export interface <Name><Suffix> {`, extract top-level members (brace
   depth 1) of the balanced block, domain = file stem. Verified: exactly six
   `*Hooks {` interfaces exist in v2.6.7 (session/permission/tool/aisdk/
   shell/push), five in v2.0.32 (no `push.ts`).
3. **Golden reference must be updated (design does not mention it).**
   `crates/analyzer/tests/golden.rs` compares the micode fixture scan against
   `docs/DEPS.md`, which lists 13 `component hook <file-stem>` lines
   (docs/DEPS.md:54-66). The fixture contains **zero** `.hook(` calls, so the
   new facet yields no hook components — all 13 lines (and any edges
   referencing them) must be removed from `docs/DEPS.md`.
4. **Storage needs a migration (design says "upserted as today").**
   `host_surfaces` stores one JSON column per list
   (`app/src/store/migrations/0010_host_surfaces.sql`); the new `hooks` list
   needs migration `0012_host_surfaces_hooks.sql`. The dead `config_json` /
   `conditional_json` / `browser_json` columns stay (NOT NULL, written as
   `'[]'`) — dropping NOT NULL columns in SQLite requires a table rebuild,
   which is not worth the churn; they become dead data.
5. **Line numbers shifted vs the design:** plugin hook facet is now
   `opencode_plugin.rs:85-94`; host dead facets are `opencode_host.rs:36-59`;
   `facet_lists` is `compat.rs:68-76`; `referenced_names` is `compat.rs:81-99`.
6. **Plugin fixture content is in a format the design never verified.**
   `scanner.rs` fixture `src/hooks/setup.ts` contains
   `ctx.tool.execute.hook("tool.execute.before", …)` — under the last-segment
   rule this yields the bogus point `execute.tool.execute.before`. The fixture
   is rewritten to verified-real formats (`ctx.tool.hook(...)`,
   `ctx.session.hook(...)`).
7. **Host hook facet icon/colour:** host facets use kind-named tokens
   (`"tool"`, `"event"`); there is no `hook` token registered in the UI colour
   seed. **Decision:** reuse the plugin hook facet's tokens
   (`icon: "settings"`, `colour: "amber"`) to avoid an unknown-token fallback.

---

## Dependency Graph

```
Batch 1 (sequential — both tasks edit scanner.rs): 1.1 → 1.2
  1.1 feat(analyzer): plugin attachment-point capture
  1.2 feat(analyzer): host hook facet + dead facet removal
Batch 2 (sequential — struct change ripples through app): 2.1 → 2.2
  2.1 feat(analyzer): HostSurfaceData hooks field + storage
  2.2 feat(analyzer): compat hooks mapping
Batch 3 (sequential): 3.1 → 3.2
  3.1 feat(ui): compat panel sections/labels
  3.2 feat(ui): i18n extract + fill ru.xlf
Batch 4: acceptance verification (no commit)
```

Tasks within a batch are ordered, not parallel: each keeps the workspace
build-green (`cargo test` from the harness-atlas root compiles the `app`
crate too), and 1.1/1.2 both touch `scanner.rs`.

**Commit rules:** conventional commits `feat(analyzer):` / `feat(ui):`, one
commit per task, committed in the harness-atlas repo. Never push.

---

## Batch 1: Analyzer capture

### Task 1.1: Plugin attachment-point capture
**Files:**
- `crates/analyzer/src/templates/opencode_plugin.rs`
- `crates/analyzer/src/scanner.rs`
- `crates/analyzer/src/template.rs` (drop the now-unused `DirStem` variant)
- `docs/DEPS.md` (golden reference)
**Depends:** none
**Commit:** `feat(analyzer): capture plugin hook attachment points`

**1.1a — `opencode_plugin.rs`: replace the DirStem facet (lines 85-94):**

```rust
        Facet {
            kind: "hook",
            icon: "settings",
            colour: "amber",
            order: 3,
            // Attachment points: literal `.hook("<name>")` calls anywhere
            // in plugin code. The domain is the receiver chain's LAST
            // segment (named group `domain`), the point name is the quoted
            // literal (named group `name`); the scanner composes
            // `<domain>.<name>`. Receiver-agnostic: `ctx.*` (micode
            // bridge) and `host.*` (tt3 bridge) both match. Dynamic
            // `hook(kind)` calls are not captured (documented limitation).
            pattern: Pattern::Regex {
                regex: r#"(?P<domain>[A-Za-z_$][\w$]*)\.hook\(\s*"(?P<name>[^"]+)""#,
                path_filter: "",
            },
            note: None,
        },
```

Replace the test `hook_facet_uses_dir_stem_pattern` (line ~214) with:

```rust
    #[test]
    fn hook_facet_captures_attachment_points() {
        let facet = OPENCODE_PLUGIN
            .facets
            .iter()
            .find(|f| f.kind == "hook")
            .expect("hook facet");
        let Pattern::Regex { regex, path_filter } = &facet.pattern else {
            panic!("hook facet must be a regex facet");
        };
        assert!(path_filter.is_empty());
        let re = regex::Regex::new(regex).unwrap();
        let caps = re.captures(r#"ctx.session.hook("prompt", handler)"#).unwrap();
        assert_eq!(caps.name("domain").unwrap().as_str(), "session");
        assert_eq!(caps.name("name").unwrap().as_str(), "prompt");
        let caps = re
            .captures(r#"host.tool.hook("execute.after", handler)"#)
            .unwrap();
        assert_eq!(caps.name("domain").unwrap().as_str(), "tool");
        assert_eq!(caps.name("name").unwrap().as_str(), "execute.after");
        let caps = re
            .captures(r#"ctx.experimental.push.hook("send", handler)"#)
            .unwrap();
        assert_eq!(caps.name("domain").unwrap().as_str(), "push");
        // Dynamic registration is not captured.
        assert!(re.captures(r#"ctx.session.hook(kind, handler)"#).is_none());
    }
```

(Add `use regex::Regex;`-style access via the fully qualified
`regex::Regex` — the `regex` crate is already an analyzer dependency.)
`template_is_self_consistent` still passes: the facet count stays 9 and
orders stay dense 0-8.

**1.1b — `scanner.rs`: named-group support in `scan_regex`.**
In `scan_regex` (line ~190) extend the wants-flags and the name extraction:

```rust
    let re = Regex::new(regex).expect("template regex must be valid");
    let wants_block = re.capture_names().any(|n| n == Some("block"));
    let wants_domain = re.capture_names().any(|n| n == Some("domain"));
```

```rust
            let Some(caps) = re.captures(line) else {
                continue;
            };
            // Named-group convention: a `name` group overrides group 1 as
            // the point name; a `domain` group prefixes it as
            // `<domain>.<name>` (attachment points). Patterns without the
            // named groups keep the group-1 behavior.
            let name = if let Some(named) = caps.name("name") {
                match caps.name("domain") {
                    Some(domain) => format!("{}.{}", domain.as_str(), named.as_str()),
                    None => named.as_str().to_string(),
                }
            } else {
                let Some(name) = caps.get(1) else {
                    continue;
                };
                name.as_str().to_string()
            };
            let name = name; // used unchanged below
```

(The `let name = name;` line is a no-op placeholder — just keep the binding
from the `if/else`. Update the `scan_regex` doc comment: after the
"group 1 is the name" bullet, add "unless the regex declares a named `name`
group, optionally composed with a named `domain` group as
`<domain>.<name>`".)

**1.1c — `scanner.rs`: fixture updates.**
Rewrite the fixture file content (line ~677):

```rust
        write(
            &root,
            "src/hooks/setup.ts",
            "ctx.tool.hook(\"tool.execute.before\", () => {});\nctx.session.hook(\"prompt\", () => {});\n",
        );
```

Replace the assertion block (line ~746):

```rust
        // Attachment points from literal .hook() calls; the domain is the
        // receiver chain's last segment.
        let hook = snap.component("hook:tool.execute.before").unwrap();
        assert_eq!(hook.source_path, "src/hooks/setup.ts");
        assert!(snap.component("hook:session.prompt").is_some());
```

If the run surfaces extra `hook:*` components from other fixture files
(`INDEX_TS` etc. contain no `.hook(` today — verified), that would be a
legitimate capture; adjust expectations accordingly, never by weakening the
facet.

**1.1d — `template.rs` + `scanner.rs`: remove `Pattern::DirStem`.**
Delete the `DirStem { dir }` variant from the `Pattern` enum
(`template.rs:~24`), the `Pattern::DirStem { dir } => { scan_dir_stem(...) }`
match arm (`scanner.rs:62-64`), and the whole `scan_dir_stem` function
(`scanner.rs:319-359`). No other facet uses it (verified: only the plugin
hook facet).

**1.1e — `docs/DEPS.md`: golden reference.**
Delete all 13 `component hook <stem>` lines (54-66) and any `edge` lines
whose endpoints reference a removed `hook:*` component (run the golden test
to enumerate them). The micode fixture has no `.hook(` calls, so the new
facet legitimately yields zero hook components for the fixture.

**Verify:**
```bash
cd /home/archuser/projects/home-repo/collection/project-stack-collection/stacks/tools/harness-atlas
cargo test
```

---

### Task 1.2: Host hook facet + dead facet removal
**Files:**
- `crates/analyzer/src/template.rs` (new `InterfaceMembers` variant)
- `crates/analyzer/src/scanner.rs` (dispatch + `scan_interface_members` + host fixture test)
- `crates/analyzer/src/templates/opencode_host.rs`
**Depends:** 1.1
**Commit:** `feat(analyzer): capture host hook surface, drop dead facets`

**1.2a — `template.rs`: add the variant** to the `Pattern` enum:

```rust
        /// Members of `export interface <Name><Suffix> { ... }` blocks.
        /// One component per top-level member key (quoted — quotes
        /// stripped — or bare identifier), named `<file-stem>.<member>`:
        /// the file stem is the domain (`session.ts` → `session.prompt`).
        /// Members are matched at brace depth 1 only, so nested shapes in
        /// the block produce nothing.
        InterfaceMembers {
            /// Substring the file's tree-relative path must contain.
            path_filter: &'static str,
            /// Interface-name suffix identifying the block (e.g. "Hooks").
            suffix: &'static str,
        },
```

**1.2b — `scanner.rs`: dispatch arm** next to the other `Pattern` arms
(line ~60):

```rust
            Pattern::InterfaceMembers { path_filter, suffix } => {
                scan_interface_members(facet, path_filter, suffix, &files, &mut components, &mut known);
            }
```

New function (place after `scan_regex`):

```rust
/// Run one `Pattern::InterfaceMembers` facet: for every code file whose
/// tree-relative path contains `path_filter`, find
/// `export interface <Name><suffix> {` and emit one component per
/// top-level member of the balanced block. The member name is the quoted
/// key (quotes stripped) or the bare identifier before `:`; the
/// component name is `<file-stem>.<member>` (the file stem is the
/// domain). Only depth-1 lines are members; the block ends when brace
/// depth returns to 0.
fn scan_interface_members(
    facet: &Facet,
    path_filter: &str,
    suffix: &str,
    files: &[SourceFile],
    components: &mut Vec<Component>,
    known: &mut BTreeSet<String>,
) {
    let anchor = Regex::new(&format!(
        r#"export\s+interface\s+[A-Za-z_$][\w$]*{suffix}\s*\{{"#
    ))
    .expect("template interface anchor must be valid");
    let member_re = Regex::new(r#"^\s*(?:readonly\s+)?(?:"([^"]+)"|([A-Za-z_$][\w$]*))\s*:"#)
        .expect("template member regex must be valid");
    for file in files {
        if !path_filter.is_empty() && !file.rel.contains(path_filter) {
            continue;
        }
        if !is_code_file(&file.rel) {
            continue;
        }
        let file_name = file.rel.rsplit('/').next().unwrap_or("");
        let Some(stem) = file_name.split('.').next().filter(|s| !s.is_empty())
        else {
            continue;
        };
        let mut in_block = false;
        let mut depth: i32 = 0;
        for line in &file.stripped {
            if !in_block {
                if anchor.is_match(line) {
                    in_block = true;
                    depth =
                        line.matches('{').count() as i32 - line.matches('}').count() as i32;
                }
                continue;
            }
            let depth_at_start = depth;
            depth += line.matches('{').count() as i32 - line.matches('}').count() as i32;
            if depth_at_start == 1 {
                if let Some(caps) = member_re.captures(line) {
                    if let Some(member) = caps.get(1).or_else(|| caps.get(2)) {
                        let name = format!("{stem}.{}", member.as_str());
                        push_unique(
                            components,
                            known,
                            Component {
                                id: format!("{}:{name}", facet.kind),
                                kind: facet.kind.to_string(),
                                name,
                                content_hash: content_hash(line),
                                source_path: file.rel.clone(),
                                metadata: BTreeMap::new(),
                                raw_content: line.clone(),
                            },
                        );
                    }
                }
            }
            if depth <= 0 {
                in_block = false;
                depth = 0;
            }
        }
    }
}
```

**1.2c — `opencode_host.rs`: replace facets 2-4 (lines 36-59)** with:

```rust
        Facet {
            kind: "hook", icon: "settings", colour: "amber", order: 2,
            // Attachment points the host offers: members of the canonical
            // `export interface <Domain>Hooks` declarations in the plugin
            // effect modules. The domain comes from the file name
            // (session.ts → session); quotes are stripped from member
            // names. The registry (`packages/core/src/plugin/hooks.ts`)
            // accepts exactly these members.
            pattern: Pattern::InterfaceMembers {
                path_filter: "packages/plugin/src/effect/",
                suffix: "Hooks",
            },
            note: None,
        },
```

Update the tests:

```rust
    #[test]
    fn host_template_has_three_facets() {
        assert_eq!(OPENCODE_HOST.facets.len(), 3);
        assert!(OPENCODE_HOST.entry_facet().is_none());
        let kinds: Vec<&str> = OPENCODE_HOST.facets.iter().map(|f| f.kind).collect();
        assert_eq!(kinds, ["tool", "event", "hook"]);
    }
```

**1.2d — `scanner.rs`: host fixture test** (same style as `plugin_fixture`):

```rust
    /// Synthetic host tree exercising the hook facet: two effect files
    /// (one with sibling interfaces that must NOT produce components)
    /// and a schema file whose `class … extends Info` no longer matches
    /// any facet.
    fn host_fixture() -> std::path::PathBuf {
        let root = temp_root("host");
        write(&root, "package.json", "{}\n");
        write(
            &root,
            "packages/plugin/src/effect/session.ts",
            "export interface SessionPrompt {\n  id: string\n}\n\nexport interface SessionHooks {\n  readonly prompt: SessionPrompt\n  readonly \"experimental.idle\": SessionIdle\n}\n",
        );
        write(
            &root,
            "packages/plugin/src/effect/push.ts",
            "export interface PushHooks {\n  readonly send: PushSend\n}\n",
        );
        write(
            &root,
            "packages/schema/src/config.ts",
            "export class Theme extends Info {}\n",
        );
        root
    }

    #[test]
    fn scan_extracts_host_hook_surface() {
        let root = host_fixture();
        let snap = scan(&OPENCODE_HOST, &root, "fixture").unwrap();
        let _ = std::fs::remove_dir_all(&root);
        let mut hooks: Vec<&str> = snap
            .components
            .iter()
            .filter(|c| c.kind == "hook")
            .map(|c| c.name.as_str())
            .collect();
        hooks.sort();
        assert_eq!(
            hooks,
            ["push.send", "session.experimental.idle", "session.prompt"]
        );
        // Dead facets no longer produce components.
        assert!(snap.components.iter().all(|c| c.kind != "config"));
        // Sibling interfaces in the same file are not members.
        assert!(!hooks.contains(&"session.id"));
    }
```

**Verify:** `cargo test` (harness-atlas root).

---

## Batch 2: Surface model + compat

### Task 2.1: `HostSurfaceData` hooks field + storage
**Files:**
- `crates/analyzer/src/opencode.rs`
- `app/src/api/compat.rs`
- `app/src/store/ops.rs`
- `app/src/store/migrations/0012_host_surfaces_hooks.sql` (new)
**Depends:** 1.2
**Commit:** `feat(analyzer): carry hook surface through host surface data`

One atomic commit: removing the three dead fields from `HostSurfaceData`
breaks every literal constructor and the store binding, so analyzer + app
land together.

**2.1a — `opencode.rs`:** the struct becomes:

```rust
pub struct HostSurfaceData {
    pub tag: String,
    pub tools: Vec<String>,
    pub events: Vec<String>,
    pub hooks: Vec<String>,
}
```

(keep the existing `serde(rename_all = "camelCase")` Serialize+Deserialize
derives — `hooks` serializes as `hooks`). `from_snapshot` (line 45-65):

```rust
        HostSurfaceData {
            tag: tag.to_string(),
            tools: names("tool"),
            events: names("event"),
            hooks: names("hook"),
        }
```

Update the test `host_surface_collects_sorted_deduped_names` (line ~144):
drop the `("config", "theme")` row, add `("hook", "session.prompt")` and a
duplicate `("hook", "session.prompt")`, and assert
`surface.hooks == vec!["session.prompt"]` alongside the existing tools/
events assertions.

**2.1b — `app/src/api/compat.rs`:** the row→data conversion (line ~130):

```rust
                    Ok::<_, ApiError>(Some(HostSurfaceData {
                        tag: row.tag.clone(),
                        tools: row.tools.clone(),
                        events: row.events.clone(),
                        hooks: row.hooks.clone(),
                    }))
```

Update every test helper that constructs `HostSurfaceData` literally
(test module, lines ~335-466) to the new three-list shape, giving hooks
values that exercise the new facet in the API tests.

**2.1c — `app/src/store/ops.rs`:**
`HostSurfaceRow` (lines 186-202) — replace the three dead json fields with:

```rust
    #[sqlx(json)]
    pub hooks: Vec<String>,
```

`upsert_host_surface` (lines 207-231) — new column list; the dead NOT NULL
columns are written as `'[]'` literals:

```rust
    sqlx::query(
        "INSERT OR REPLACE INTO host_surfaces \
         (id, project_id, tag, sdk_range, tools_json, events_json, \
         hooks_json, config_json, conditional_json, browser_json, created_at) \
         VALUES (?, ?, ?, ?, ?, ?, ?, ?, ?, ?, ?)",
    )
    .bind(uuid::Uuid::new_v4().to_string())
    .bind(project_id)
    .bind(&surface.tag)
    .bind(Option::<String>::None)
    .bind(serde_json::to_string(&surface.tools)?)
    .bind(serde_json::to_string(&surface.events)?)
    .bind(serde_json::to_string(&surface.hooks)?)
    .bind("[]") // dead column (former config list), kept for schema stability
    .bind("[]") // dead column (former conditional-tool list)
    .bind("[]") // dead column (former browser-tool list)
    .bind(now_rfc3339())
    .execute(pool)
    .await?;
```

`list_host_surfaces` (lines 234-249) — SELECT aliases only live columns:

```rust
        "SELECT id, project_id, tag, sdk_range, \
         tools_json AS tools, events_json AS events, hooks_json AS hooks, \
         created_at \
         FROM host_surfaces WHERE project_id = ? ORDER BY tag",
```

Update the in-memory `MockStore` row construction (line ~998) and the store
tests (lines ~1585-1638) to the new row shape.

**2.1d — `app/src/store/migrations/0012_host_surfaces_hooks.sql` (new):**

```sql
-- 0012_host_surfaces_hooks.sql
-- The hooks list of HostSurfaceData: attachment points offered by the
-- host's `<Domain>Hooks` interfaces. Existing rows backfill as empty;
-- they are repopulated by rescanning the host tree. The dead
-- config/conditional/browser columns stay (NOT NULL, written as '[]'
-- from now on) — dropping them would require a SQLite table rebuild.
ALTER TABLE host_surfaces ADD COLUMN hooks_json TEXT NOT NULL DEFAULT '[]';
```

(Migrations are picked up by name order by the embedded migrator — no
registration list to edit; verify how `app/src/store/sqlite.rs` embeds
migrations and follow that pattern.)

`app/src/importer/jobs.rs` needs **no change**: it upserts the
`scan_host_surface` result as-is. `app/src/api/rescan.rs` tests only read
`tag`/`tools` from rows — they compile unchanged.

**Verify:** `cargo test` (harness-atlas root).

---

### Task 2.2: Compat hooks mapping
**File:** `crates/analyzer/src/compat.rs`
**Depends:** 2.1
**Commit:** `feat(analyzer): map hook attachment points in compat`

**2.2a — `facet_lists` (lines 68-76):**

```rust
/// Which plugin facet maps to which host-surface list.
fn facet_lists(surface: &HostSurfaceData) -> Vec<(&'static str, &Vec<String>)> {
    vec![
        ("tools", &surface.tools),
        ("events", &surface.events),
        ("hooks", &surface.hooks),
    ]
}
```

**2.2b — `referenced_names` (lines 81-99):**

```rust
    let kind = match facet {
        "tools" => "tool",
        "events" => "event",
        "hooks" => "hook",
        _ => return Vec::new(),
    };
```

**2.2c — rename derivation stays tools/events-only.** `derive_renames` /
`derive_token_renames` keep working on the tools and events lists; the
hooks facet reports missing names without rename suggestions (a missing
attachment point is «Не поддерживается хостом», not a rename). If the
rename call site filters by facet key, leave that filter as-is; if it runs
for every facet, restrict it to `tools`/`events`.

**2.2d — tests.** Update the `surface(tag, tools, events)` helper to accept
and fill `hooks`; adjust existing tests that referenced the removed
config/conditionalTools/browserTools facets. Add:

```rust
    #[test]
    fn hook_points_subset_of_host_surface_is_full() {
        let snapshot = snapshot_with_hooks(&["session.prompt", "tool.execute.after"]);
        let surface = surface_with_hooks(
            "v2.6.7",
            &["session.prompt", "session.context", "session.compaction", "tool.execute.after"],
        );
        let report = check(&snapshot, &surface, None, None);
        let hooks = report.facets.iter().find(|f| f.facet == "hooks").unwrap();
        assert_eq!(hooks.verdict, Verdict::Full);
        assert!(hooks.missing.is_empty());
    }

    #[test]
    fn missing_hook_point_is_flagged_without_rename() {
        let snapshot = snapshot_with_hooks(&["session.prompt", "session.generate"]);
        let surface = surface_with_hooks("v2.6.7", &["session.prompt"]);
        let report = check(&snapshot, &surface, None, None);
        let hooks = report.facets.iter().find(|f| f.facet == "hooks").unwrap();
        assert_eq!(hooks.missing, vec!["session.generate".to_string()]);
        assert!(hooks.renamed.is_empty(), "hooks never get rename suggestions");
    }

    #[test]
    fn empty_plugin_hook_side_is_vacuous() {
        let snapshot = snapshot_with_hooks(&[]);
        let surface = surface_with_hooks("v2.6.7", &["session.prompt"]);
        let report = check(&snapshot, &surface, None, None);
        let hooks = report.facets.iter().find(|f| f.facet == "hooks").unwrap();
        assert_eq!(hooks.referenced_count, 0);
        assert!(hooks.missing.is_empty());
    }
```

(Use the module's existing snapshot/surface fixture builders; add
`snapshot_with_hooks` / `surface_with_hooks` wrappers if the helpers don't
already take hook lists. Follow the existing "honest semantics" pattern of
the tools facet where a vacuous facet must not fail the report.)

**Verify:** `cargo test` (harness-atlas root).

---

## Batch 3: UI

### Task 3.1: Compat panel sections and labels
**File:** `app/ui/src/features/versions/components/compat-panel.ts`
**Depends:** 2.2 (the `hooks` facet key must exist on the wire)
**Commit:** `feat(ui): render hook attachment points in compat panel`

**3.1a — `facetLabel` (lines 79-94):** drop `config`/`conditionalTools`/
`browserTools` cases; rename the two live ones; add hooks:

```ts
function facetLabel(facet: string): string {
  switch (facet) {
    case 'tools':
      return msg('Plugin tools');
    case 'events':
      return msg('Host events');
    case 'hooks':
      return msg('Attachment points');
    default:
      return facet;
  }
}
```

**3.1b — `facetHint` (lines 98-117):** drop the three dead cases; add:

```ts
    case 'hooks':
      return msg(
        'Hook attachment points the plugin registers via .hook(); each must be offered by the host.'
      );
```

**3.1c — missing chip label, facet-aware.** Add next to the other label
helpers:

```ts
/** Label for the missing-names chip group; hooks use the dedicated
    "not supported" wording. */
function missingLabel(facet: string): string {
  return facet === 'hooks'
    ? msg('Not supported by host:')
    : msg('Missing from host:');
}
```

and in `renderFacet` (line ~582) replace
`${msg('Missing from host:')}` with `${missingLabel(facet.facet)}`.

No structural changes: the panel already renders one section per facet from
the report, so removing the dead backend facets removes their sections
automatically.

**Verify:**
```bash
cd /home/archuser/projects/home-repo/collection/project-stack-collection/stacks/tools/harness-atlas/app/ui
bun test && bun run build
```

---

### Task 3.2: i18n extract + fill ru.xlf
**File:** `app/ui/xliff/ru.xlf`
**Depends:** 3.1
**Commit:** `feat(ui): localize compat panel hook labels`

```bash
cd /home/archuser/projects/home-repo/collection/project-stack-collection/stacks/tools/harness-atlas/app/ui
bun i18n:extract
```

Then fill every `<target>` the extract left empty in `app/ui/xliff/ru.xlf`
(new/changed source strings get new unit ids):

| Source | ru target |
| --- | --- |
| `Plugin tools` | `Инструменты плагина` |
| `Host events` | `События хоста` |
| `Attachment points` | `Точки подключения` |
| `Not supported by host:` | `Не поддерживается хостом:` |
| `Hook attachment points the plugin registers via .hook(); each must be offered by the host.` | `Точки подключения, которые плагин регистрирует через .hook(); каждая должна поддерживаться хостом.` |

The extract removes the units of the deleted strings (`Config`,
`Conditional tools`, `Browser tools` and their three hints). Verify no
unfilled units remain:

```bash
rtk grep -c "<target></target>" app/ui/xliff/ru.xlf   # must be 0 (or no match)
cd app/ui && bun run build
```

**Verify:** `bun run build` (app/ui) — the build fails on unfilled units if
the pipeline enforces it; either way grep must show zero empty targets.

---

## Batch 4: Acceptance verification (no commit)

1. **Rescan stored host trees** — stored `host_surfaces` rows have empty
   `hooks_json` until rescanned. For each host project in the running app:
   `POST /api/projects/{host}/rescan`. Host trees live at
   `app/data/trees/opencode/{v2.0.32,v2.1.2,v2.4.2,v2.6.5,v2.6.6,v2.6.7}`.
2. **tt3 v0.12.1 vs host v2.6.7** —
   `GET /api/projects/{tt3}/compat?version=v0.12.1&tag=v2.6.7`. Expected:
   hooks facet full; the plugin's captured points
   `{session.prompt, session.context, session.compaction, tool.execute.after}`
   all present in the host surface (v2.6.7 `SessionHooks` has 16 members
   including prompt/context/compaction; `ToolHooks` has execute.before/
   execute.after) → overall verdict **full** (given tools/events also pass).
3. **Current micode** — expected hooks facet full with captured points
   `{session.prompt, session.compaction, tool.execute.after,
   permission.evaluate}`; the dynamic `session.context`/`session.generate`
   registrations (`hook(kind)` with a variable) are **not captured** — a
   documented design limitation, not a missing-name flag.
4. **Older host honesty** — v2.0.32 has no `push.ts`: its surface has no
   `push.*` hooks; a plugin registering `push.send` shows
   «Не поддерживается хостом» against v2.0.32 and full against v2.6.7.
5. **Panel** — three sections render: «Точки подключения», «События хоста»,
   «Инструменты плагина»; the dead Configuration / Conditional tools /
   Browser tools sections are gone; missing hook chips read
   «Не поддерживается хостом:».

---

## Risks

- **Named-group convention** changes `scan_regex` semantics for future
  facets; documented in the function doc comment, backward compatible.
- **`InterfaceMembers` depth tracking** assumes the interface opens and its
  members are one-per-line (verified in v2.0.32 and v2.6.7); a one-line
  interface `export interface XHooks { a: T }` yields no members —
  acceptable for the verified formats.
- **Stored host rows** show empty hooks until rescanned (migration
  backfills `'[]'`); the compat hooks facet against a stale row reports
  everything missing — rescan is part of acceptance.
- **Golden reference churn** (`docs/DEPS.md`) is the largest mechanical
  edit; driven entirely by the golden test output.
