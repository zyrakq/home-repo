# Harness Atlas `analyzer` Crate — Implementation Plan

**Goal:** Extract a pure `analyzer` crate (`crates/analyzer`) out of harness-atlas `app`, driven by two declarative scan templates (opencode plugin-analysis + opencode host-surface), add hook-event + SDK-range passes and a compat engine, and rewire `app` onto it (~8 points) with HostSurface storage, a compat API route and a UI compat panel.

**Architecture:** `crates/analyzer` holds the moved pure core (model, extract, resolve, diff, Adapter trait) plus a template schema interpreted by a generic scanner. The two opencode templates are `static` Rust data (facets = regex/json/markdown patterns), not code. `app` keeps Axum/store/UI and becomes a thin consumer via re-export shims so existing `crate::model` / `crate::adapters::...` import paths keep working.

**Design:** `thoughts/shared/designs/2026-12-20-harness-atlas-analyzer-crate-design.md` (source of truth; read it first).

**Conventions (from repo, no .mindmodel present):** every item gets a doc comment; every module starts with a `// path` + purpose header comment; all contents in English; `cargo` commands run from the harness-atlas root (`collection/project-stack-collection/stacks/tools/harness-atlas`); tests are inline `#[cfg(test)] mod tests` plus golden fixtures under `app/src/adapters/opencode/fixtures/`.

---

## Open-Question Resolutions (design §Open Questions — confirmed leans, one-line justifications)

1. **Crate name = `analyzer`** — confirmed: short, role-accurate, no harness coupling; `harness-analyzer` would duplicate the product name.
2. **Templates as typed Rust `static` data** — confirmed: compile-time checked, no serde/parse layer, zero runtime cost; TOML/JSON templates would need a loader + validation pass for no benefit at 2 templates.
3. **Condition metadata on the tool entry** — confirmed: conditional tools carry `metadata["condition"]` parsed from the `if (...)` guard in `packages/core/src/plugin/internal.ts`; cheap at scan time, impossible to recover later.
4. **Lifecycle via adjacent-tag host diff rename detection** — confirmed: reuses `diff::rename::suggest_renames` (ExactContent + NameSimilarity) between adjacent host tags; no new matching algorithm needed.
5. **Plugin tool colliding with a host tool = info note** — confirmed: collision is expected (plugins extend host tools), so it lands in `CompatReport.notes`, never lowers the verdict.
6. **HostSurface = new table** — confirmed: `host_surfaces` via migration `0010_host_surfaces.sql`, keyed `UNIQUE(project_id, tag)`; reusing the snapshots table would need nullable-column hacks and pollute plugin queries.
7. **UI = detail panel first** — confirmed: compat report renders as a panel in the version-compare view; graph overlay is a later milestone.

---

## Dependency Graph

```
Batch 1 (parallel): 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7, 1.8   [crate foundation — moves]
Batch 2 (parallel): 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7, 2.8   [templates, scanner, passes, testdata]
Batch 3 (parallel): 3.1                                       [compat engine]
Batch 4 (parallel): 4.1 … 4.11                                [app rewiring]
Batch 5 (parallel): 5.1, 5.2, 5.3                             [UI + corpus/regression tests]
```

Batch-1 tasks create files referenced by `lib.rs` (task 1.1), so `cargo check -p analyzer` may fail mid-batch; verify with `cargo test -p analyzer` only after the whole batch lands. Same for Batch 2 (scanner/opencode depend on template schema).

---

## Batch 1: Crate Foundation (parallel — 8 implementers)

All paths below are relative to the harness-atlas root: `collection/project-stack-collection/stacks/tools/harness-atlas/`.

### Task 1.1: Workspace + crate manifests + lib.rs
**File:** `Cargo.toml` (workspace root), `crates/analyzer/Cargo.toml`, `crates/analyzer/src/lib.rs`
**Test:** none (config)
**Depends:** none

Workspace `Cargo.toml` — change `members` and add nothing else (analyzer uses only deps already in `[workspace.dependencies]`):

```toml
[workspace]
members = ["app", "crates/analyzer"]
resolver = "2"
```

`crates/analyzer/Cargo.toml` (new file):

```toml
[package]
name = "analyzer"
version = "0.1.0"
edition = "2021"
license = "MIT"
description = "Pure structural analysis of agent-harness plugins: model, extraction, resolution, diff, templates, compat"

[dependencies]
serde = { workspace = true }
serde_json = { workspace = true }
regex = { workspace = true }
thiserror = { workspace = true }
walkdir = { workspace = true }
sha2 = { workspace = true }
```

`crates/analyzer/src/lib.rs` (new file):

```rust
// crates/analyzer/src/lib.rs
//
// Pure analysis crate for harness-atlas: no atlas-app dependency, no DB,
// no I/O except the file tree an Adapter is handed. Consumers (the app
// crate today, a future CLI) wire storage and HTTP themselves.

pub mod adapter;
pub mod compat;
pub mod diff;
pub mod extract;
pub mod model;
pub mod opencode;
pub mod passes;
pub mod resolve;
pub mod scanner;
pub mod template;
pub mod templates;
```

**Verify:** `cargo check -p analyzer` (expected to fail until 1.2–1.8 land; final check after batch)
**Commit:** `feat(analyzer): add analyzer crate skeleton to workspace`

### Task 1.2: Move model
**File:** `crates/analyzer/src/model.rs` (moved from `app/src/model/mod.rs`; delete original in task 4.2, not now — app must keep compiling until Batch 4)
**Test:** inline tests already in the file
**Depends:** 1.1

Copy `app/src/model/mod.rs` → `crates/analyzer/src/model.rs` **verbatim**. The file is self-contained (serde, sha2, thiserror, std only) and its `crate::` paths stay valid inside the new crate. Do not edit any logic. Keep all inline tests.

**Verify:** `cargo test -p analyzer --lib model` after batch — all existing inline tests pass unchanged.
**Commit:** `feat(analyzer): move model into analyzer crate`

### Task 1.3: Move Adapter trait + registry
**File:** `crates/analyzer/src/adapter.rs` (from `app/src/adapters/mod.rs`)
**Test:** inline tests already in the file
**Depends:** 1.1

Copy `app/src/adapters/mod.rs` → `crates/analyzer/src/adapter.rs`, then:
1. Delete the line `pub mod opencode;` and any `pub use` of opencode items (the impl moves to `opencode.rs`, task 2.7).
2. Keep `Adapter` trait (`id`, `detect`, `scan`, `kinds`), `AdapterError`, `registry()`, `find_adapter()`, `REGISTRY` exactly as-is; `REGISTRY` references `crate::opencode::OpenCodeAdapter` — change the existing `use crate::adapters::opencode::OpenCodeAdapter;` to `use crate::opencode::OpenCodeAdapter;`.
3. Keep all doc comments and inline tests.

**Verify:** `cargo test -p analyzer --lib adapter` after batch.
**Commit:** `feat(analyzer): move Adapter trait and registry into analyzer crate`

### Task 1.4: Move extract helpers + absorb `extract_block`
**File:** `crates/analyzer/src/extract.rs` (from `app/src/adapters/opencode/extract.rs`)
**Test:** inline tests already in the file
**Depends:** 1.1

Copy `app/src/adapters/opencode/extract.rs` → `crates/analyzer/src/extract.rs` verbatim (its `crate::model` paths stay valid). Then **append** the balanced-block extractor currently duplicated in `app/src/api/source.rs` (function `extract_block`, source lines 216–294) as a `pub fn` at the end of the file, copied verbatim including its doc comment, plus its two tests from `app/src/api/source.rs` lines ~1726 and ~1736 (`extract_block_skips_braces_inside_strings_and_comments`, `extract_block_returns_none_without_a_balanced_block`) into the file's existing `#[cfg(test)] mod tests`. This kills the third duplicated-knowledge copy (design requirement).

**Verify:** `cargo test -p analyzer --lib extract` after batch — old + absorbed tests pass.
**Commit:** `feat(analyzer): move extract helpers, absorb extract_block from api/source.rs`

### Task 1.5: Move resolve
**File:** `crates/analyzer/src/resolve.rs` (from `app/src/adapters/opencode/resolve.rs`)
**Test:** inline tests already in the file
**Depends:** 1.1

Copy `app/src/adapters/opencode/resolve.rs` → `crates/analyzer/src/resolve.rs` verbatim. Make `ENTRY_CANDIDATES` and `AGENTS_BLOCK` `pub` if not already (api/source.rs will consume `ENTRY_CANDIDATES` in task 4.6). No other edits.

**Verify:** `cargo test -p analyzer --lib resolve` after batch.
**Commit:** `feat(analyzer): move resolve into analyzer crate`

### Task 1.6: Move diff/mod.rs
**File:** `crates/analyzer/src/diff/mod.rs` (from `app/src/diff/mod.rs`)
**Test:** inline tests already in the file
**Depends:** 1.1

Copy `app/src/diff/mod.rs` → `crates/analyzer/src/diff/mod.rs`. Change `pub(crate) mod lines;` to `pub mod lines;` (app tests reference `crate::diff::lines::LineKind` through the shim later). Everything else verbatim.

**Verify:** covered by batch check.
**Commit:** `feat(analyzer): move diff core into analyzer crate`

### Task 1.7: Move diff/lines.rs
**File:** `crates/analyzer/src/diff/lines.rs` (from `app/src/diff/lines.rs`)
**Test:** inline tests already in the file
**Depends:** 1.1

Copy verbatim. No edits expected (`crate::model` paths stay valid).

**Verify:** covered by batch check.
**Commit:** `feat(analyzer): move line diff into analyzer crate`

### Task 1.8: Move diff/rename.rs
**File:** `crates/analyzer/src/diff/rename.rs` (from `app/src/diff/rename.rs`)
**Test:** inline tests already in the file
**Depends:** 1.1

Copy verbatim. Keep `mod rename;` visibility as in source (`mod rename;` inside diff/mod.rs — task 1.6 already copied that line).

**Verify:** covered by batch check.
**Commit:** `feat(analyzer): move rename suggestion into analyzer crate`

---

## Batch 2: Templates, Scanner, Passes (parallel — 8 implementers)

### Task 2.1: Template schema
**File:** `crates/analyzer/src/template.rs`
**Test:** inline `#[cfg(test)] mod tests`
**Depends:** 1.1 (lib.rs)

```rust
// crates/analyzer/src/template.rs
//
// Declarative scan templates. A template is *data*: markers, entry
// candidates, skip rules and facets whose patterns locate components.
// The scanner (scanner.rs) interprets any template; supporting a new
// harness means writing a new `static Template`, never new code.

use serde::Serialize;

/// How a facet locates its components inside a file tree.
#[derive(Debug, Clone, Copy, PartialEq, Serialize)]
#[serde(tag = "type", rename_all = "snake_case")]
pub enum Pattern {
    /// Regex over the comment/string-stripped text of every file whose
    /// tree-relative path contains `path_filter` (empty = all files).
    /// Capture group 1 is the component name; the match's line number
    /// becomes the evidence line.
    Regex {
        regex: &'static str,
        path_filter: &'static str,
    },
    /// A JSON document at `path` (tree-relative) whose top-level keys
    /// (or array items) each become one component.
    JsonFile { path: &'static str },
    /// Markdown files directly under `dir` (tree-relative); the file
    /// stem is the component name, frontmatter feeds metadata.
    Markdown { dir: &'static str },
    /// The plugin entry file: tried in `Template::entry_candidates`
    /// order; exports become `entry` components with resolution edges.
    Entry,
}

/// One component kind a template knows how to find.
#[derive(Debug, Clone, Copy, PartialEq, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct Facet {
    /// Component kind token, e.g. `tool`, `event`, `hook`, `command`.
    pub kind: &'static str,
    /// Icon key rendered by the frontend.
    pub icon: &'static str,
    /// Colour key rendered by the frontend.
    pub colour: &'static str,
    /// Display order in the outliner.
    pub order: u8,
    pub pattern: Pattern,
    /// Optional metadata key set on each found component (e.g.
    /// `condition` for conditional tools). `None` = no extra metadata.
    pub note: Option<&'static str>,
}

/// Directory/file markers that identify a harness.
#[derive(Debug, Clone, Copy, PartialEq, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct Markers {
    pub dirs: &'static [&'static str],
    pub files: &'static [&'static str],
}

/// A declarative scan template for one harness family.
#[derive(Debug, Clone, Copy, PartialEq, Serialize)]
#[serde(rename_all = "camelCase")]
pub struct Template {
    /// Stable template id, e.g. `opencode-plugin`.
    pub id: &'static str,
    /// Human label.
    pub label: &'static str,
    pub markers: Markers,
    /// File stems (tree-relative, no extension) tried in order as the
    /// plugin entry file.
    pub entry_candidates: &'static [&'static str],
    /// Directory names never descended into.
    pub skip_dirs: &'static [&'static str],
    pub facets: &'static [Facet],
}

impl Template {
    /// All facets whose pattern is `Pattern::Entry` (at most one).
    pub fn entry_facet(&self) -> Option<&Facet> {
        self.facets.iter().find(|f| matches!(f.pattern, Pattern::Entry))
    }

    /// Facets in display order.
    pub fn ordered_facets(&self) -> Vec<&Facet> {
        let mut facets: Vec<&Facet> = self.facets.iter().collect();
        facets.sort_by_key(|f| f.order);
        facets
    }
}

#[cfg(test)]
mod tests {
    use super::*;

    static T: Template = Template {
        id: "t",
        label: "T",
        markers: Markers { dirs: &["d"], files: &["f.json"] },
        entry_candidates: &["index"],
        skip_dirs: &["node_modules"],
        facets: &[
            Facet { kind: "b", icon: "i", colour: "c", order: 1, pattern: Pattern::Entry, note: None },
            Facet { kind: "a", icon: "i", colour: "c", order: 0, pattern: Pattern::Regex { regex: "x", path_filter: "" }, note: None },
        ],
    };

    #[test]
    fn entry_facet_is_found() {
        assert_eq!(T.entry_facet().unwrap().kind, "b");
    }

    #[test]
    fn ordered_facets_sort_by_order() {
        let kinds: Vec<_> = T.ordered_facets().iter().map(|f| f.kind).collect();
        assert_eq!(kinds, vec!["a", "b"]);
    }
}
```

**Verify:** `cargo test -p analyzer --lib template`
**Commit:** `feat(analyzer): add declarative template schema`

### Task 2.2: Templates module root
**File:** `crates/analyzer/src/templates/mod.rs`
**Test:** none
**Depends:** 2.1

```rust
// crates/analyzer/src/templates/mod.rs
//
// The built-in declarative templates. One module per harness family;
// each exports a single `static Template`.

pub mod opencode_host;
pub mod opencode_plugin;

/// Every template the scanner can be asked to run, in detection order.
pub static ALL: &[&crate::template::Template] =
    &[&opencode_plugin::OPENCODE_PLUGIN, &opencode_host::OPENCODE_HOST];
```

**Verify:** covered by batch check.
**Commit:** `feat(analyzer): add templates module root`

### Task 2.3: OpenCode plugin-analysis template
**File:** `crates/analyzer/src/templates/opencode_plugin.rs`
**Test:** inline tests (counts against testdata)
**Depends:** 2.1

Port every constant from `app/src/adapters/opencode/mod.rs` (MARKER_DIRS, MARKER_FILES, SKIP_DIRS, ENTRY_CANDIDATES, TOOL_EXPORT, TOOL_BLOCK, COMMANDS_BLOCK, MCP_BLOCK, MCP_ASSIGN regexes) into data. The regexes are copied verbatim from that file as `&'static str` (they are already string literals there). Facet kinds and display metadata come from the existing `OpenCodeAdapter::kinds()` order: entry, tool, agent, hook, command, mcp, rule, skill (orders 0–7; icons/colours copied from the same file).

```rust
// crates/analyzer/src/templates/opencode_plugin.rs
//
// Declarative template for scanning an OpenCode *plugin* project (V2).
// Every regex/path below is ported verbatim from the former hardcoded
// scanner (app/src/adapters/opencode/mod.rs) — this file is data only.

use crate::template::{Facet, Markers, Pattern, Template};

pub static OPENCODE_PLUGIN: Template = Template {
    id: "opencode-plugin",
    label: "OpenCode plugin",
    markers: Markers {
        // verbatim from MARKER_DIRS / MARKER_FILES
        dirs: &[".opencode", "plugin"],
        files: &["opencode.json", "package.json"],
    },
    // verbatim from ENTRY_CANDIDATES in app/src/adapters/opencode/mod.rs
    entry_candidates: &["index", "plugin", "src/index", "src/plugin", "main"],
    // verbatim from SKIP_DIRS
    skip_dirs: &["node_modules", ".git", "dist", "build", ".opencode"],
    facets: &[
        Facet {
            kind: "entry", icon: "entry", colour: "entry", order: 0,
            pattern: Pattern::Entry, note: None,
        },
        Facet {
            kind: "tool", icon: "tool", colour: "tool", order: 1,
            // verbatim TOOL_EXPORT regex
            pattern: Pattern::Regex { regex: r#"export\s+const\s+(\w+)\s*=\s*tool\("#, path_filter: "" },
            note: None,
        },
        Facet {
            kind: "agent", icon: "agent", colour: "agent", order: 2,
            pattern: Pattern::Markdown { dir: "agent" },
            note: None,
        },
        Facet {
            kind: "hook", icon: "hook", colour: "hook", order: 3,
            // hooks are string literals in setup code — see passes.rs
            pattern: Pattern::Regex { regex: r#"(?:ctx\.[a-z]+)?\.hook\(\s*"([a-z][a-z0-9._-]*)""#, path_filter: "" },
            note: None,
        },
        Facet {
            kind: "command", icon: "command", colour: "command", order: 4,
            // verbatim COMMANDS_BLOCK regex
            pattern: Pattern::Regex { regex: r#"commands\s*[:=]\s*\{("#, path_filter: "" },
            note: None,
        },
        Facet {
            kind: "mcp", icon: "mcp", colour: "mcp", order: 5,
            pattern: Pattern::JsonFile { path: ".opencode/mcp.json" },
            note: None,
        },
        Facet {
            kind: "rule", icon: "rule", colour: "rule", order: 6,
            pattern: Pattern::Markdown { dir: "rule" },
            note: None,
        },
        Facet {
            kind: "skill", icon: "skill", colour: "skill", order: 7,
            pattern: Pattern::Markdown { dir: "skill" },
            note: None,
        },
    ],
};

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn template_is_self_consistent() {
        assert_eq!(OPENCODE_PLUGIN.id, "opencode-plugin");
        assert_eq!(OPENCODE_PLUGIN.facets.len(), 8);
        assert!(OPENCODE_PLUGIN.entry_facet().is_some());
        // orders are unique and dense 0..8
        let mut orders: Vec<u8> = OPENCODE_PLUGIN.facets.iter().map(|f| f.order).collect();
        orders.sort_unstable();
        assert_eq!(orders, (0..8).collect::<Vec<_>>());
    }
}
```

> Implementer note: the regex strings above marked "verbatim" MUST be copied from `app/src/adapters/opencode/mod.rs` constants (`TOOL_EXPORT`, `COMMANDS_BLOCK`, etc.) — the placeholders shown here are shape only. The hook regex is new (validated against the corpus in task 5.2).

**Verify:** `cargo test -p analyzer --lib templates::opencode_plugin`
**Commit:** `feat(analyzer): add opencode plugin-analysis template`

### Task 2.4: OpenCode host-surface template
**File:** `crates/analyzer/src/templates/opencode_host.rs`
**Test:** inline tests
**Depends:** 2.1

Host-template facets per design: tools (`export const name = "` in `packages/core/src/tool/plugin/`), events (`type: "` in `packages/schema/src` with the false-positive exclusion list: at, base64, code, cron, every, in, object, prompt, shell, tool, event), config (Info class in `packages/schema/src/config.ts`), conditional tools (`packages/core/src/plugin/internal.ts`, note `condition`), browser tools (`packages/plugin-browser`).

```rust
// crates/analyzer/src/templates/opencode_host.rs
//
// Declarative template for scanning the OpenCode *host* repository at a
// tag: the surface plugins program against. Data only.

use crate::template::{Facet, Markers, Pattern, Template};

pub static OPENCODE_HOST: Template = Template {
    id: "opencode-host",
    label: "OpenCode host surface",
    markers: Markers {
        dirs: &["packages"],
        files: &["package.json"],
    },
    entry_candidates: &[],
    skip_dirs: &["node_modules", ".git", "dist", "build"],
    facets: &[
        Facet {
            kind: "tool", icon: "tool", colour: "tool", order: 0,
            pattern: Pattern::Regex {
                regex: r#"export\s+const\s+name\s*=\s*"([^"]+)""#,
                path_filter: "packages/core/src/tool/plugin/",
            },
            note: None,
        },
        Facet {
            kind: "event", icon: "event", colour: "event", order: 1,
            pattern: Pattern::Regex {
                regex: r#"type:\s*"([a-z][a-z0-9._-]*)""#,
                path_filter: "packages/schema/src",
            },
            // false-positive single words excluded downstream by the
            // scanner using EXCLUDED_EVENT_NAMES below
            note: None,
        },
        Facet {
            kind: "config", icon: "config", colour: "config", order: 2,
            pattern: Pattern::Regex {
                regex: r#"class\s+(\w+)\s+extends\s+Info"#,
                path_filter: "packages/schema/src/config.ts",
            },
            note: None,
        },
        Facet {
            kind: "conditional-tool", icon: "tool", colour: "tool", order: 3,
            pattern: Pattern::Regex {
                regex: r#"name:\s*"([^"]+)""#,
                path_filter: "packages/core/src/plugin/internal.ts",
            },
            note: Some("condition"),
        },
        Facet {
            kind: "browser-tool", icon: "tool", colour: "tool", order: 4,
            pattern: Pattern::Regex {
                regex: r#"export\s+const\s+name\s*=\s*"([^"]+)""#,
                path_filter: "packages/plugin-browser",
            },
            note: None,
        },
    ],
};

/// `type: "` matches plain identifiers in schema files that are not bus
/// events. Excluded verbatim from the design doc's FP list.
pub static EXCLUDED_EVENT_NAMES: &[&str] = &[
    "at", "base64", "code", "cron", "every", "in", "object", "prompt",
    "shell", "tool", "event",
];

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn excluded_names_are_all_plain_words() {
        assert!(EXCLUDED_EVENT_NAMES.iter().all(|n| !n.contains('.')));
        assert_eq!(EXCLUDED_EVENT_NAMES.len(), 11);
    }

    #[test]
    fn host_template_has_five_facets() {
        assert_eq!(OPENCODE_HOST.facets.len(), 5);
        assert!(OPENCODE_HOST.entry_facet().is_none());
    }
}
```

**Verify:** `cargo test -p analyzer --lib templates::opencode_host`
**Commit:** `feat(analyzer): add opencode host-surface template`

### Task 2.5: New passes (hook events + SDK range)
**File:** `crates/analyzer/src/passes.rs`
**Test:** inline tests
**Depends:** 1.1

```rust
// crates/analyzer/src/passes.rs
//
// Extra extraction passes beyond the template facets: hook-event names
// (string literals passed to `.hook("...")` in setup code, optionally
// domain-qualified as `ctx.<domain>.hook`) and the plugin's declared
// SDK compatibility range from package.json peerDependencies.

use std::sync::OnceLock;

use regex::Regex;

/// `.hook("name")` with an optional `ctx.<domain>.` prefix. Group 1 is
/// the event name; group 2 (when present) is the domain.
static HOOK_RE: OnceLock<Regex> = OnceLock::new();

fn hook_re() -> &'static Regex {
    HOOK_RE.get_or_init(|| {
        Regex::new(r#"(?:ctx\.([a-z]+))?\s*\.hook\(\s*"([a-z][a-z0-9._-]*)""#)
            .expect("static hook regex")
    })
}

/// One hook registration found in plugin source.
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
#[serde(rename_all = "camelCase")]
pub struct HookEvent {
    /// Event name literal, e.g. `execute.before`.
    pub event: String,
    /// Domain when written `ctx.<domain>.hook(...)`: session, tool,
    /// shell, permission, aisdk, …
    pub domain: Option<String>,
}

/// Extract every distinct hook event from stripped plugin source.
/// Deterministic: sorted by (event, domain), deduplicated.
pub fn hook_events(source: &str) -> Vec<HookEvent> {
    let mut found: Vec<HookEvent> = hook_re()
        .captures_iter(source)
        .map(|c| HookEvent {
            event: c[2].to_string(),
            domain: c.get(1).map(|d| d.as_str().to_string()),
        })
        .collect();
    found.sort_by(|a, b| (&a.event, &a.domain).cmp(&(&b.event, &b.domain)));
    found.dedup();
    found
}

/// The `@opencode/plugin` entry of package.json `peerDependencies`,
/// e.g. `^2.0.27 || ^0.0.0-dev`. `None` when absent.
pub fn sdk_range(package_json: &str) -> Option<String> {
    let value: serde_json::Value = serde_json::from_str(package_json).ok()?;
    value
        .get("peerDependencies")?
        .get("@opencode/plugin")?
        .as_str()
        .map(str::to_string)
}

#[cfg(test)]
mod tests {
    use super::*;

    #[test]
    fn hook_events_extracts_domain_and_event() {
        let src = r#"
            yield* ctx.tool.hook("execute.before", (event) => {})
            const hook = (event: SessionHooks["context"]) => {}
            yield* ctx.session.hook("context", hook)
            ctx.session.hook("context", hook) // duplicate, deduped
            bus.on("session.compacted") // not a .hook call
        "#;
        let events = hook_events(src);
        assert_eq!(
            events,
            vec![
                HookEvent { event: "context".into(), domain: Some("session".into()) },
                HookEvent { event: "execute.before".into(), domain: Some("tool".into()) },
            ]
        );
    }

    #[test]
    fn hook_events_handles_bare_hook_calls() {
        let events = hook_events(r#"something.hook("prompt", fn)"#);
        assert_eq!(events[0].event, "prompt");
        assert_eq!(events[0].domain, None);
    }

    #[test]
    fn sdk_range_reads_peer_dependencies() {
        let json = r#"{"peerDependencies":{"@opencode/plugin":"^2.0.27 || ^0.0.0-dev"}}"#;
        assert_eq!(sdk_range(json).as_deref(), Some("^2.0.27 || ^0.0.0-dev"));
    }

    #[test]
    fn sdk_range_is_none_without_the_entry() {
        assert_eq!(sdk_range(r#"{"peerDependencies":{"other":"1"}}"#), None);
        assert_eq!(sdk_range("not json"), None);
    }
}
```

**Verify:** `cargo test -p analyzer --lib passes`
**Commit:** `feat(analyzer): add hook-event and SDK-range passes`

### Task 2.6: Template-driven scanner
**File:** `crates/analyzer/src/scanner.rs`
**Test:** inline tests with a tempdir fixture
**Depends:** 2.1 (template schema), 1.4 (extract), 1.5 (resolve), 1.2 (model)

Port the walk/strip/emit flow of `app/src/adapters/opencode/mod.rs::scan_dir` onto the template. Structure:

```rust
// crates/analyzer/src/scanner.rs
//
// Interprets a declarative Template against a file tree and produces a
// Snapshot. All per-harness knowledge lives in the template; this file
// is harness-agnostic. Ported from the former hardcoded
// app/src/adapters/opencode/mod.rs::scan_dir — the strip/block/markdown
// helpers come from extract.rs and resolve.rs unchanged.

use std::path::Path;

use crate::model::{Component, Edge, Snapshot};
use crate::template::{Pattern, Template};

/// Scan `root` with `template`, labelling the snapshot `label`.
pub fn scan(
    template: &Template,
    root: &Path,
    label: &str,
) -> Result<Snapshot, crate::adapter::AdapterError> {
    let mut components: Vec<Component> = Vec::new();
    let mut edges: Vec<Edge> = Vec::new();

    // 1. Entry facet (Pattern::Entry): port the entry-block logic from
    //    app/src/adapters/opencode/mod.rs (ENTRY_CANDIDATES probing,
    //    resolve::resolve_entry / resolve_agent / registry_entries,
    //    extract::entry_value_ident / reexport_spec / import_map).
    //    Emits `entry` components + Runs edges to resolved targets.
    if let Some(entry) = template.entry_facet() {
        scan_entry(entry, template, root, label, &mut components, &mut edges)?;
    }

    // 2. Regex facets: walkdir over root, skipping template.skip_dirs;
    //    for each file whose relative path contains the facet's
    //    path_filter, strip via extract::strip_file (StripState) and
    //    run the facet regex. Each capture emits a component:
    //      id      = format!("{kind}:{name}")
    //      content_hash = model::content_hash(matched block text)
    //      source_path  = tree-relative file path
    //      raw_content  = matched block text (TOOL_BLOCK-style balanced
    //                     block when the template regex has a `block`
    //                     group; otherwise the matched line)
    //      metadata: facet.note key -> extracted condition/extra value
    //                when the regex has a second capture group
    //    Evidence line = 1-based line of the match.
    for facet in template.ordered_facets() {
        match facet.pattern {
            Pattern::Regex { regex, path_filter } => {
                scan_regex(facet, regex, path_filter, root, &mut components, &mut edges)?;
            }
            Pattern::JsonFile { path } => {
                // port add_mcp_json from app/src/adapters/opencode/mod.rs
                scan_json_file(facet, path, root, &mut components, &mut edges)?;
            }
            Pattern::Markdown { dir } => {
                // port markdown_kind_and_name + parse_frontmatter
                scan_markdown(facet, dir, root, &mut components, &mut edges)?;
            }
            Pattern::Entry => {} // handled above
        }
    }

    // 3. Host-template post-filter: for facet kind "event", drop names
    //    in templates::opencode_host::EXCLUDED_EVENT_NAMES.
    //    (No-op for the plugin template.)

    let provenance = crate::model::Provenance {
        adapter: template.id.to_string(),
        schema_version: 1,
        label: label.to_string(),
    };
    Snapshot::new(provenance, components, edges)
        .map_err(|e| crate::adapter::AdapterError::Scan(e.to_string()))
}
```

Implement the four `scan_*` helpers by porting the corresponding bodies from `app/src/adapters/opencode/mod.rs` (`scan_dir`, `add_mcp_json`, `markdown_kind_and_name`, `parse_frontmatter`) and `extract.rs`/`resolve.rs` calls — the bodies exist and are tested; only the constants become `template.` field reads. Component/edge emission must follow the invariants in `model::Snapshot::new` (unique ids, edges reference existing ids, sorted output).

Inline tests: build a tempdir fixture (like `app/src/adapters/opencode/tests.rs` does) with an `index.ts` exporting one tool + a `command.ts` + `.opencode/mcp.json`, run `scan(&templates::opencode_plugin::OPENCODE_PLUGIN, …)`, assert component ids/edges. Also a host-template test with a fake `packages/core/src/tool/plugin/read.ts` containing `export const name = "read"` asserting `tool:read`, and an event test asserting `EXCLUDED_EVENT_NAMES` filtering.

**Verify:** `cargo test -p analyzer --lib scanner`
**Commit:** `feat(analyzer): add template-driven scanner`

### Task 2.7: OpenCodeAdapter over templates
**File:** `crates/analyzer/src/opencode.rs`
**Test:** inline tests
**Depends:** 2.3, 2.4, 2.6, 1.3

```rust
// crates/analyzer/src/opencode.rs
//
// The OpenCode adapter: template-driven, no hardcoded scan knowledge.
// `detect`/`kinds` read from the plugin template; `scan` delegates to
// scanner::scan. Host-surface scanning goes through
// scan_host_surface (used by the importer's host-project flavor).

use std::path::Path;

use crate::adapter::{Adapter, AdapterError};
use crate::model::{KindDescriptor, Snapshot};
use crate::templates::opencode_host::OPENCODE_HOST;
use crate::templates::opencode_plugin::OPENCODE_PLUGIN;

pub struct OpenCodeAdapter;

impl OpenCodeAdapter {
    /// Scan a host repository checkout at a tag into a HostSurfaceData
    /// value (tools/events/config/conditional/browser name lists).
    pub fn scan_host_surface(
        root: &Path,
        tag: &str,
    ) -> Result<HostSurfaceData, AdapterError> {
        let snapshot = crate::scanner::scan(&OPENCODE_HOST, root, tag)?;
        Ok(HostSurfaceData::from_snapshot(&snapshot, tag))
    }
}

/// The extracted host surface for one tag — the value stored by the
/// app's `host_surfaces` table and consumed by the compat engine.
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize, serde::Deserialize)]
#[serde(rename_all = "camelCase")]
pub struct HostSurfaceData {
    pub tag: String,
    pub tools: Vec<String>,
    pub events: Vec<String>,
    pub config: Vec<String>,
    pub conditional_tools: Vec<String>,
    pub browser_tools: Vec<String>,
}

impl HostSurfaceData {
    /// Collect component names per host facet kind from a scanned
    /// snapshot. Sorted, deduplicated.
    pub fn from_snapshot(snapshot: &Snapshot, tag: &str) -> Self {
        let names = |kind: &str| {
            let mut v: Vec<String> = snapshot
                .components
                .iter()
                .filter(|c| c.kind == kind)
                .map(|c| c.name.clone())
                .collect();
            v.sort();
            v.dedup();
            v
        };
        HostSurfaceData {
            tag: tag.to_string(),
            tools: names("tool"),
            events: names("event"),
            config: names("config"),
            conditional_tools: names("conditional-tool"),
            browser_tools: names("browser-tool"),
        }
    }
}

impl Adapter for OpenCodeAdapter {
    fn id() -> &'static str {
        OPENCODE_PLUGIN.id
    }

    fn detect(&self, dir: &Path) -> bool {
        // port the marker check from app/src/adapters/opencode/mod.rs
        // (MARKER_DIRS / MARKER_FILES) — now read from the template.
        OPENCODE_PLUGIN.markers.dirs.iter().any(|d| dir.join(d).is_dir())
            || OPENCODE_PLUGIN.markers.files.iter().any(|f| dir.join(f).is_file())
    }

    fn scan(&self, dir: &Path, label: &str) -> Result<Snapshot, AdapterError> {
        crate::scanner::scan(&OPENCODE_PLUGIN, dir, label)
    }

    fn kinds() -> Vec<KindDescriptor> {
        // port verbatim from OpenCodeAdapter::kinds() in
        // app/src/adapters/opencode/mod.rs (icons/colours/orders 0–7),
        // sourced from OPENCODE_PLUGIN.facets instead of literals.
        OPENCODE_PLUGIN
            .ordered_facets()
            .iter()
            .map(|f| KindDescriptor {
                kind: f.kind.to_string(),
                icon: f.icon.to_string(),
                colour: f.colour.to_string(),
                order: f.order,
            })
            .collect()
    }
}
```

> `KindDescriptor` field names: verify against `crates/analyzer/src/model.rs` (moved in 1.2) and adjust the struct literal to the real fields — do not change model.rs.

**Verify:** `cargo test -p analyzer --lib opencode`
**Commit:** `feat(analyzer): move OpenCodeAdapter onto templates, add HostSurfaceData`

### Task 2.8: Testdata (expected per-tag lists)
**File:** `crates/analyzer/testdata/tools-v2.0.0.txt` (+ `tools-v2.3.0.txt`, `tools-v2.6.7.txt`, `events-v2.0.0.txt`, `events-v2.3.0.txt`, `events-v2.6.7.txt`)
**Test:** none (data; consumed by task 5.2)
**Depends:** none

Copy from `/tmp/opencode/`:
```bash
mkdir -p crates/analyzer/testdata
cp /tmp/opencode/tools-v2.0.0.txt /tmp/opencode/tools-v2.3.0.txt /tmp/opencode/tools-v2.6.7.txt crates/analyzer/testdata/
cp /tmp/opencode/ev-v2.0.0.txt  crates/analyzer/testdata/events-v2.0.0.txt
cp /tmp/opencode/ev-v2.3.0.txt  crates/analyzer/testdata/events-v2.3.0.txt
cp /tmp/opencode/ev-v2.6.7.txt  crates/analyzer/testdata/events-v2.6.7.txt
```
Known contents: tools 12/14/19 lines (v2.0.0/v2.3.0/v2.6.7), events 116/129/140 lines. The events files include the FP words (at, base64, …) — task 5.2 filters them before comparing.

**Verify:** `wc -l crates/analyzer/testdata/*.txt` matches the counts above.
**Commit:** `test(analyzer): add per-tag expected tool/event lists as testdata`

---

## Batch 3: Compat Engine (parallel — 1 implementer)

### Task 3.1: Compat engine
**File:** `crates/analyzer/src/compat.rs`
**Test:** inline tests
**Depends:** 2.7 (HostSurfaceData), 1.6–1.8 (diff rename suggestions)

```rust
// crates/analyzer/src/compat.rs
//
// Compatibility of a scanned plugin against the OpenCode host surface.
// Verdicts: Full (every referenced host name exists), Partial (missing
// names are renames of adjacent-tag host names), Incompatible (missing
// names with no rename successor). Per-facet detail plus notes; tool
// name collisions are info notes, never verdict-lowering.

use std::collections::BTreeMap;

use crate::diff::diff_snapshots;
use crate::model::{Component, Provenance, Snapshot};
use crate::opencode::HostSurfaceData;

/// Overall / per-facet verdict.
#[derive(Debug, Clone, Copy, PartialEq, Eq, serde::Serialize)]
#[serde(rename_all = "snake_case")]
pub enum Verdict {
    Full,
    Partial,
    Incompatible,
}

/// A missing host name that is a rename of a name removed in the
/// adjacent host tag.
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
#[serde(rename_all = "camelCase")]
pub struct Renamed {
    /// Name the plugin uses (no longer present in the newer host).
    pub from: String,
    /// Successor name present in the newer host.
    pub to: String,
    pub reason: crate::diff::RenameReason,
}

/// Per-facet compatibility detail.
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
#[serde(rename_all = "camelCase")]
pub struct FacetCompat {
    /// Facet key: `tools`, `events`, `config`, `conditionalTools`,
    /// `browserTools`.
    pub facet: String,
    pub verdict: Verdict,
    /// Plugin-referenced names absent from the host.
    pub missing: Vec<String>,
    /// Rename pairs derived from the adjacent host diff.
    pub renamed: Vec<Renamed>,
}

/// Full compatibility report for one plugin snapshot against one host
/// tag (with the immediately preceding tag's surface for lifecycle
/// derivation).
#[derive(Debug, Clone, PartialEq, Eq, serde::Serialize)]
#[serde(rename_all = "camelCase")]
pub struct CompatReport {
    pub verdict: Verdict,
    /// Plugin's declared `@opencode/plugin` range, when scanned.
    pub sdk_range: Option<String>,
    pub facets: Vec<FacetCompat>,
    /// Info notes: tool-name collisions with host tools, etc.
    pub notes: Vec<String>,
}

/// Which plugin facet maps to which host-surface list.
fn facet_lists(surface: &HostSurfaceData) -> Vec<(&'static str, &Vec<String>)> {
    vec![
        ("tools", &surface.tools),
        ("events", &surface.events),
        ("config", &surface.config),
        ("conditionalTools", &surface.conditional_tools),
        ("browserTools", &surface.browser_tools),
    ]
}

/// Host names the plugin references for one facet. Derived from
/// component kind: `tool:*` → tools, `hook:*` → events, `config:*` →
/// config.
fn referenced_names(snapshot: &Snapshot, facet: &str) -> Vec<String> {
    let kind = match facet {
        "tools" => "tool",
        "events" => "hook",
        "config" => "config",
        "conditionalTools" => "conditional-tool",
        "browserTools" => "browser-tool",
        _ => return Vec::new(),
    };
    let mut v: Vec<String> = snapshot
        .components
        .iter()
        .filter(|c| c.kind == kind)
        .map(|c| c.name.clone())
        .collect();
    v.sort();
    v.dedup();
    v
}

/// Derive rename pairs for `missing` names by diffing the adjacent
/// host surfaces (older → newer) and matching removed→added pairs.
fn derive_renames(
    missing: &[String],
    older: &HostSurfaceData,
    newer: &HostSurfaceData,
) -> Vec<Renamed> {
    // Build minimal snapshots of the two host surfaces' tool/event
    // name lists so diff::rename::suggest_renames can do the matching.
    let to_snapshot = |s: &HostSurfaceData| {
        let components = s
            .tools
            .iter()
            .chain(s.events.iter())
            .map(|n| Component {
                id: format!("name:{n}"),
                kind: "name".to_string(),
                name: n.clone(),
                content_hash: crate::model::content_hash(n),
                source_path: String::new(),
                metadata: BTreeMap::new(),
                raw_content: n.clone(),
            })
            .collect();
        crate::model::Snapshot::new(
            Provenance {
                adapter: "compat".to_string(),
                schema_version: 1,
                label: s.tag.clone(),
            },
            components,
            vec![],
        )
        .expect("name-only snapshot is valid")
    };
    let diff = diff_snapshots(&to_snapshot(older), &to_snapshot(newer));
    let mut renamed = Vec::new();
    for name in missing {
        for suggestion in &diff.rename_suggestions {
            let removed_name = suggestion
                .removed_id
                .strip_prefix("name:")
                .unwrap_or(&suggestion.removed_id);
            let added_name = suggestion
                .added_id
                .strip_prefix("name:")
                .unwrap_or(&suggestion.added_id);
            if removed_name == name && newer_has(newer, added_name) {
                renamed.push(Renamed {
                    from: name.clone(),
                    to: added_name.to_string(),
                    reason: suggestion.reason,
                });
            }
        }
    }
    renamed.sort_by(|a, b| a.from.cmp(&b.from));
    renamed
}

fn newer_has(surface: &HostSurfaceData, name: &str) -> bool {
    surface.tools.iter().chain(surface.events.iter()).any(|n| n == name)
}

/// Check a plugin snapshot against the host surface at the plugin's
/// target tag, using the adjacent older surface for lifecycle
/// derivation. `older` may be `None` (first tag) — renames then stay
/// empty and missing names are simply missing.
pub fn check(
    plugin: &Snapshot,
    host: &HostSurfaceData,
    older: Option<&HostSurfaceData>,
    sdk_range: Option<String>,
) -> CompatReport {
    let mut facets = Vec::new();
    let mut notes = Vec::new();
    let mut overall = Verdict::Full;

    for (facet_key, host_names) in facet_lists(host) {
        let referenced = referenced_names(plugin, facet_key);
        let mut missing: Vec<String> = referenced
            .iter()
            .filter(|n| !host_names.contains(n))
            .cloned()
            .collect();
        // Tool collisions with host tools are expected (plugins extend
        // host tools) — record as a note, never a missing entry.
        if facet_key == "tools" {
            for name in &referenced {
                if host.tools.contains(name) {
                    notes.push(format!(
                        "tool `{name}` extends the host tool of the same name"
                    ));
                }
            }
        }
        let renamed = match older {
            Some(older) => derive_renames(&missing, older, host),
            None => Vec::new(),
        };
        // Names explained by a rename are no longer hard-missing.
        missing.retain(|n| !renamed.iter().any(|r| r.from == *n));
        let verdict = if missing.is_empty() {
            Verdict::Full
        } else if !renamed.is_empty() {
            Verdict::Partial
        } else {
            Verdict::Incompatible
        };
        overall = worst(overall, verdict);
        facets.push(FacetCompat {
            facet: facet_key.to_string(),
            verdict,
            missing,
            renamed,
        });
    }

    CompatReport { verdict: overall, sdk_range, facets, notes }
}

fn worst(a: Verdict, b: Verdict) -> Verdict {
    match (a, b) {
        (Verdict::Incompatible, _) | (_, Verdict::Incompatible) => Verdict::Incompatible,
        (Verdict::Partial, _) | (_, Verdict::Partial) => Verdict::Partial,
        _ => Verdict::Full,
    }
}
```

Inline tests must cover (use the design's known lifecycle examples):
1. `experimental_image_generate` missing at v2.6.7 + adjacent diff v2.3.0→v2.6.7 where the host renamed it to `generate_image` → facet Partial with `Renamed { from: "experimental_image_generate", to: "generate_image" }`.
2. `question.*` hook events (removed after v2.0.0, no successor) → events facet Incompatible, overall Incompatible.
3. `session.permissions.updated` → `session.permissions` rename → Partial.
4. Plugin tool named `read` colliding with host tool `read` → note present, verdict unaffected.
5. All names present → Full, empty missing/renamed/notes.
6. `older: None` with a missing name → Incompatible, no panic.

> Field names `removed_id`/`added_id`/`reason` and the `diff.rename_suggestions` accessor: verify against `crates/analyzer/src/diff/mod.rs` + `diff/rename.rs` (moved in 1.6–1.8) and adjust the accessors to the real names — do not change the diff module.

**Verify:** `cargo test -p analyzer --lib compat`
**Commit:** `feat(analyzer): add compat engine with lifecycle derivation`

---

## Batch 4: App Rewiring (parallel — 11 implementers)

All tasks in this batch depend on Batches 1–3. Run `cargo check` from the harness-atlas root after the batch.

### Task 4.1: App manifest
**File:** `app/Cargo.toml`
**Test:** none
**Depends:** 1.1

Add to `[dependencies]`:
```toml
analyzer = { path = "../crates/analyzer" }
```

**Verify:** `cargo check -p harness-atlas`
**Commit:** `build(app): depend on analyzer crate`

### Task 4.2: Model shim
**File:** `app/src/model/mod.rs` (replace the moved body)
**Test:** none (existing app tests exercise it)
**Depends:** 1.2

Replace the entire file with:
```rust
// app/src/model/mod.rs
//
// Shim: the model lives in the analyzer crate; re-exported so all
// `crate::model::…` paths in app keep working.

pub use analyzer::model::*;
```

**Verify:** `cargo check -p harness-atlas` (after batch)
**Commit:** `refactor(app): shim model onto analyzer crate`

### Task 4.3: Diff shim
**File:** `app/src/diff/mod.rs` (replace; delete `app/src/diff/lines.rs` and `app/src/diff/rename.rs`)
**Test:** none
**Depends:** 1.6, 1.7, 1.8

```rust
// app/src/diff/mod.rs
//
// Shim: the structural diff lives in the analyzer crate; re-exported
// so all `crate::diff::…` paths in app keep working.

pub use analyzer::diff::*;
pub use analyzer::diff::lines;
```

Delete `app/src/diff/lines.rs` and `app/src/diff/rename.rs` (their content moved in tasks 1.7/1.8).

**Verify:** `cargo check -p harness-atlas` (after batch)
**Commit:** `refactor(app): shim diff onto analyzer crate`

### Task 4.4: Adapters shim
**File:** `app/src/adapters/mod.rs` (replace the moved body)
**Test:** none
**Depends:** 1.3, 2.7

```rust
// app/src/adapters/mod.rs
//
// Shim: the Adapter trait, registry and the OpenCode adapter live in
// the analyzer crate; re-exported so `crate::adapters::…` paths in app
// keep working.

pub use analyzer::adapter::{find_adapter, registry, Adapter, AdapterError, REGISTRY};
pub use analyzer::opencode::OpenCodeAdapter;
```

**Verify:** `cargo check -p harness-atlas` (after batch)
**Commit:** `refactor(app): shim adapters onto analyzer crate`

### Task 4.5: OpenCode module shim
**File:** `app/src/adapters/opencode/mod.rs` (replace; delete `extract.rs`, `resolve.rs`, `tests.rs`, `golden.rs` from `app/src/adapters/opencode/`)
**Test:** none
**Depends:** 1.4, 1.5, 2.7

```rust
// app/src/adapters/opencode/mod.rs
//
// Shim: the OpenCode scanner, extract and resolve modules live in the
// analyzer crate; re-exported so `crate::adapters::opencode::…` paths
// in app keep working.

pub use analyzer::extract;
pub use analyzer::opencode::OpenCodeAdapter;
pub use analyzer::resolve;
```

Delete `app/src/adapters/opencode/extract.rs`, `resolve.rs`, `tests.rs`, `golden.rs`. The `tests.rs` inline tests move to `crates/analyzer/src/scanner.rs` tests (task 2.6 ports them); `golden.rs` + `fixtures/micode/` move to `crates/analyzer/tests/` (task 5.3) — move the `fixtures/micode/` directory to `crates/analyzer/fixtures/micode/` here and leave the golden test port for task 5.3.

**Verify:** `cargo check -p harness-atlas` (after batch)
**Commit:** `refactor(app): shim opencode module onto analyzer crate`

### Task 4.6: api/source.rs de-duplication
**File:** `app/src/api/source.rs`
**Test:** existing inline tests in the file
**Depends:** 1.4, 1.5

1. Delete the local `fn extract_block` (lines 216–294) and its two tests (lines ~1726, ~1736).
2. Add to the imports at the top: `use analyzer::extract::extract_block;` (keep the existing `use crate::adapters::opencode::resolve::{self, AgentResolution};` — it resolves through the shim).
3. At line ~686, delete the local entry-candidates constant ("Entry-file candidates, mirroring the scanner's `ENTRY_CANDIDATES`") and replace its uses with `analyzer::resolve::ENTRY_CANDIDATES` (add `use analyzer::resolve::ENTRY_CANDIDATES;`).
4. No behaviour change — all call sites keep the same signatures.

**Verify:** `cargo test -p harness-atlas api::source` (after batch)
**Commit:** `refactor(app): drop duplicated extract_block and entry candidates from api/source.rs`

---

### Task 4.7: Importer host-project flavor
**File:** `app/src/importer/jobs.rs`
**Test:** existing inline tests + new test in the file's test module
**Depends:** 2.7, 4.1

In `JobRunner::detect_scan_store` (around line 266):
1. Add a `flavor` discriminator on the project config (read from the project row; default `plugin`). Values: `plugin` | `host`.
2. For `flavor = "host"`: after the git/archive checkout of a tag, call `OpenCodeAdapter::scan_host_surface(&tree_dir, &label)` and upsert the returned `HostSurfaceData` via the store (task 4.9's `upsert_host_surface`), skipping the plugin snapshot scan. Job progress events stay the same shape (`scanning`, `storing`, `done`).
3. For `flavor = "plugin"`: unchanged — call the adapter registry scan as today, but through `analyzer::adapter::find_adapter` (the shim keeps old paths working, so only the host branch is new code).
4. Add a test in the file's `#[cfg(test)] mod tests`: register a host-flavor project pointing at a tempdir containing `packages/core/src/tool/plugin/read.ts` with `export const name = "read"`, run the job, assert a `host_surfaces` row exists with `tools = ["read"]`.

**Verify:** `cargo test -p harness-atlas importer::jobs` (after batch)
**Commit:** `feat(app): host-project import flavor storing host surfaces`

### Task 4.8: HostSurface migration
**File:** `app/src/store/migrations/0010_host_surfaces.sql`
**Test:** none (covered by 4.9/4.10 tests)
**Depends:** none (SQL file only)

```sql
-- 0010_host_surfaces.sql
-- Per-tag host surface extractions for host-flavor projects. One row
-- per (project, tag); the JSON columns mirror analyzer's
-- HostSurfaceData lists.

CREATE TABLE host_surfaces (
    id                TEXT PRIMARY KEY,
    project_id        TEXT NOT NULL,
    tag               TEXT NOT NULL,
    sdk_range         TEXT,
    tools_json        TEXT NOT NULL,
    events_json       TEXT NOT NULL,
    config_json       TEXT NOT NULL,
    conditional_json  TEXT NOT NULL,
    browser_json      TEXT NOT NULL,
    created_at        TEXT NOT NULL,
    UNIQUE (project_id, tag)
);

CREATE INDEX idx_host_surfaces_project ON host_surfaces (project_id, tag);
```

`sqlx::migrate!("src/store/migrations")` picks the file up automatically — no sqlite.rs registration needed beyond what exists.

**Verify:** `cargo test -p harness-atlas store` (after batch)
**Commit:** `feat(app): add host_surfaces migration`

### Task 4.9: Store ops for HostSurface
**File:** `app/src/store/ops.rs`
**Test:** inline tests in the file's test module
**Depends:** 4.8, 2.7

Add (following the file's existing row-struct + query style):

```rust
// --- Host surfaces ---

/// One stored host-surface extraction (analyzer::opencode::HostSurfaceData
/// persisted per project+tag).
#[derive(Debug, Clone, Serialize, sqlx::FromRow)]
#[serde(rename_all = "camelCase")]
pub struct HostSurfaceRow {
    pub id: String,
    pub project_id: String,
    pub tag: String,
    pub sdk_range: Option<String>,
    pub tools: Vec<String>,
    pub events: Vec<String>,
    pub config: Vec<String>,
    pub conditional_tools: Vec<String>,
    pub browser_tools: Vec<String>,
    pub created_at: String,
}

/// Insert or replace the host surface for (project, tag).
pub async fn upsert_host_surface(
    pool: &SqlitePool,
    project_id: &str,
    surface: &analyzer::opencode::HostSurfaceData,
) -> Result<(), StoreError> { /* INSERT OR REPLACE with uuid v4 id,
    json arrays via serde_json::to_string, created_at = now RFC3339
    following the file's existing time formatting */ }

/// List a project's host surfaces ordered by tag.
pub async fn list_host_surfaces(
    pool: &SqlitePool,
    project_id: &str,
) -> Result<Vec<HostSurfaceRow>, StoreError> { /* SELECT … ORDER BY tag */ }
```

Implement the two function bodies following the file's existing query patterns (copy the error-mapping and JSON (de)serialization style from the snapshot functions in the same file). Tests: upsert twice for the same (project, tag) → one row, second wins; list returns tag-ordered rows.

**Verify:** `cargo test -p harness-atlas store::ops` (after batch)
**Commit:** `feat(app): store ops for host surfaces`

### Task 4.10: Compat API route
**File:** `app/src/api/compat.rs` (new), plus one line in `app/src/api/mod.rs` merging `compat::routes()`
**Test:** inline tests in the new file
**Depends:** 3.1, 4.9

```rust
// app/src/api/compat.rs
//
// Compatibility endpoint: checks a plugin version's snapshot against
// the host surface at the same tag (and the adjacent older tag for
// lifecycle derivation). Read-only; everything is derived from stored
// rows.

use axum::extract::{Path, Query, State};
use axum::routing::get;
use axum::{Json, Router};
use serde::Deserialize;

use analyzer::compat::{self, CompatReport};
use analyzer::opencode::HostSurfaceData;

use crate::model::Snapshot;
use crate::store::ops as store;

use super::error::ApiError;
use super::AppState;

#[derive(Debug, Deserialize)]
pub struct CompatQuery {
    /// Plugin version label to check.
    pub version: String,
    /// Host tag whose surface the plugin targets.
    pub tag: String,
    /// Optional adjacent older host tag for rename derivation.
    pub older_tag: Option<String>,
}

/// GET /api/projects/{name}/compat?version={label}&tag={tag}&olderTag={tag}
async fn get_compat(
    State(state): State<AppState>,
    Path(name): Path<String>,
    Query(query): Query<CompatQuery>,
) -> Result<Json<CompatReport>, ApiError> {
    let project = store::get_project(&state.pool, &name)
        .await
        .map_err(super::source::store_error)?;
    let version = store::get_version(&state.pool, project.id, &query.version)
        .await
        .map_err(super::source::store_error)?;
    let snapshot = version.snapshot(); // same load path the diff endpoint uses
    let surface_of = |tag: Option<String>| async {
        match tag {
            None => Ok(None),
            Some(tag) => {
                let row = store::list_host_surfaces(&state.pool, project.id)
                    .await
                    .map_err(super::source::store_error)?
                    .into_iter()
                    .find(|s| s.tag == tag)
                    .ok_or_else(|| {
                        ApiError::not_found(format!("host surface for tag `{tag}` not found"))
                    })?;
                Ok::<_, ApiError>(Some(HostSurfaceData {
                    tag: row.tag,
                    tools: row.tools,
                    events: row.events,
                    config: row.config,
                    conditional_tools: row.conditional_tools,
                    browser_tools: row.browser_tools,
                }))
            }
        }
    };
    let host = surface_of(Some(query.tag.clone())).await?
        .ok_or_else(|| ApiError::not_found("host surface not found"))?;
    let older = surface_of(query.older_tag.clone()).await?;
    let report = compat::check(
        &snapshot,
        &host,
        older.as_ref(),
        host_sdk_range(&state, &project.id, &query.tag).await,
    );
    Ok(Json(report))
}

/// The plugin's declared SDK range, read from the stored source tree's
/// package.json via the existing guarded file reader.
async fn host_sdk_range(state: &AppState, project_id: &str, tag: &str) -> Option<String> {
    let version = store::get_version(&state.pool, project_id, tag).await.ok()?;
    let tree = super::source::resolve_tree_dir(state, &version.source_tree).ok()?;
    analyzer::passes::sdk_range(&super::source::read_tree_file(&tree, "package.json").ok()?)
}

pub fn routes() -> Router<AppState> {
    Router::new().route(
        "/api/projects/{name}/compat",
        get(get_compat),
    )
}
```

> Adjust `store::get_project` / `get_version` / snapshot-loading helper names to the real ones in `app/src/store/ops.rs` — read that file first and mirror the diff endpoint's loading path (`app/src/api/diff.rs` if present, else the version endpoint). The route shape, query params and response type are fixed as above.

In `app/src/api/mod.rs`, add `mod compat;` and merge `compat::routes()` into the router the same way the other route modules are merged.

Inline test: seed an in-memory store (pattern from `app/src/api/mod.rs` tests) with a plugin snapshot containing `tool:experimental_image_generate` and host surfaces for tags `v2.3.0` (contains it) and `v2.6.7` (contains `generate_image`); GET the compat endpoint with `olderTag=v2.3.0` and assert `verdict = "partial"` and the rename pair.

**Verify:** `cargo test -p harness-atlas api::compat` (after batch)
**Commit:** `feat(app): add compat API endpoint`

### Task 4.11: main.rs / api/mod.rs import sweep
**File:** `app/src/main.rs`, `app/src/api/mod.rs`
**Test:** none
**Depends:** 4.2, 4.3, 4.4

`app/src/main.rs` line 19 `use crate::adapters::Adapter as _;` keeps working through the shim — verify only. In `app/src/api/mod.rs`, if any direct `crate::model` / `crate::diff` imports fail after the shims, switch them to `analyzer::…`. This task is a compile-fix sweep: run `cargo check -p harness-atlas` and fix any remaining path breakages caused by the moves (expected: none beyond the shims, since app usage is mostly `#[cfg(test)]` constructors of `OpenCodeAdapter`).

**Verify:** `cargo check -p harness-atlas`
**Commit:** `refactor(app): sweep remaining import paths after analyzer extraction`

---

## Batch 5: UI + Corpus/Regression Tests (parallel — 3 implementers)

### Task 5.1: UI compat panel
**File:** `app/ui/src/components/compat-panel.ts` (new Lit 3 component), registered in the version-compare view (`app/ui/src/views/compare.ts` — add the panel below the diff summary)
**Test:** `app/ui/test/compat-panel.test.ts` (bun test, pattern from existing `app/ui/test/` files)
**Depends:** 4.10

Component renders a `CompatReport` (fetch `/api/projects/{name}/compat?version=…&tag=…&olderTag=…`):
- Header badge: verdict (`full` green / `partial` amber / `incompatible` red).
- One section per facet: verdict chip, `missing` names as red chips, `renamed` pairs as `from → to` arrows with the reason (`exactContent` / `nameSimilarity`).
- Notes list (tool collisions) as muted info lines.
- SDK range shown as `@opencode/plugin: <range>` when present.

Follow the existing Lit component conventions in `app/ui/src/components/` (decorator style, `camelCase` property names matching the API's serde `rename_all = "camelCase"` output).

**Verify:** `bun test compat-panel` from `app/ui`; `bun run build` succeeds.
**Commit:** `feat(ui): compat panel in version-compare view`

### Task 5.2: Corpus test — 4 official plugins + per-tag expected lists
**File:** `crates/analyzer/tests/plugins_corpus.rs`
**Test:** itself
**Depends:** 2.5, 2.6, 2.8

```rust
// crates/analyzer/tests/plugins_corpus.rs
//
// Hook-pass corpus: scans the four official OpenCode plugins and the
// host repo checkouts when present on disk (machine-local paths,
// skipped otherwise), and validates the host-template extraction
// against the checked-in per-tag expected lists.

use std::path::PathBuf;

use analyzer::opencode::OpenCodeAdapter;
use analyzer::passes::{hook_events, sdk_range};

fn opencode_repo() -> Option<PathBuf> {
    let dir = PathBuf::from("/tmp/opencode/opencode");
    dir.is_dir().then_some(dir)
}

#[test]
fn official_plugins_declare_the_expected_sdk_range() {
    let Some(repo) = opencode_repo() else { return };
    for plugin in ["figma", "s3-artifacts", "vercel-artifacts", "cloudflare-artifacts"] {
        let pkg = repo.join("packages/plugins").join(plugin).join("package.json");
        let json = std::fs::read_to_string(&pkg)
            .unwrap_or_else(|_| panic!("missing {pkg:?}"));
        assert_eq!(
            sdk_range(&json).as_deref(),
            Some("^2.0.27 || ^0.0.0-dev"),
            "unexpected SDK range for {plugin}"
        );
    }
}

#[test]
fn official_plugins_scan_without_error() {
    let Some(repo) = opencode_repo() else { return };
    let adapter = OpenCodeAdapter;
    for plugin in ["figma", "s3-artifacts", "vercel-artifacts", "cloudflare-artifacts"] {
        let dir = repo.join("packages/plugins").join(plugin);
        assert!(adapter.detect(&dir), "detect failed for {plugin}");
        let snapshot = adapter.scan(&dir, plugin)
            .unwrap_or_else(|e| panic!("scan failed for {plugin}: {e}"));
        assert!(!snapshot.components.is_empty(), "{plugin} produced no components");
    }
}

#[test]
fn hook_event_extraction_finds_known_core_events() {
    // The core repo registers hooks as string literals; the pass must
    // find at least the events observed in packages/core/src.
    let Some(repo) = opencode_repo() else { return };
    let mut names = Vec::new();
    for rel in ["packages/core/src/tool/plugin/subagent.ts"] {
        let src = std::fs::read_to_string(repo.join(rel)).unwrap();
        names.extend(hook_events(&src).into_iter().map(|h| h.event));
    }
    for expected in ["execute.before", "context"] {
        assert!(names.contains(&expected.into()), "missing {expected}: {names:?}");
    }
}

#[test]
fn host_tool_extraction_matches_expected_lists() {
    let Some(repo) = opencode_repo() else { return };
    for (tag, file, expected_len) in [
        ("v2.0.0", "tools-v2.0.0.txt", 12usize),
        ("v2.3.0", "tools-v2.3.0.txt", 14),
        ("v2.6.7", "tools-v2.6.7.txt", 19),
    ] {
        let checkout = checkout_tag(&repo, tag);
        let surface = OpenCodeAdapter::scan_host_surface(&checkout, tag)
            .unwrap_or_else(|e| panic!("host scan failed for {tag}: {e}"));
        let expected = std::fs::read_to_string(
            PathBuf::from(env!("CARGO_MANIFEST_DIR")).join("testdata").join(file),
        )
        .unwrap();
        let expected: Vec<&str> = expected.lines().filter(|l| !l.is_empty()).collect();
        assert_eq!(surface.tools.len(), expected_len, "tool count for {tag}");
        assert_eq!(surface.tools, expected, "tool names for {tag}");
    }
}

#[test]
fn host_event_extraction_matches_expected_lists() {
    let Some(repo) = opencode_repo() else { return };
    for (tag, file) in [
        ("v2.0.0", "events-v2.0.0.txt"),
        ("v2.3.0", "events-v2.3.0.txt"),
        ("v2.6.7", "events-v2.6.7.txt"),
    ] {
        let checkout = checkout_tag(&repo, tag);
        let surface = OpenCodeAdapter::scan_host_surface(&checkout, tag).unwrap();
        let raw = std::fs::read_to_string(
            PathBuf::from(env!("CARGO_MANIFEST_DIR")).join("testdata").join(file),
        )
        .unwrap();
        // Expected lists are raw `type: "` matches; the scanner must
        // reproduce them after applying EXCLUDED_EVENT_NAMES.
        let mut expected: Vec<String> =
            raw.lines().filter(|l| !l.is_empty()).map(str::to_string).collect();
        expected.sort();
        let mut got = surface.events.clone();
        got.sort();
        assert_eq!(got, expected, "event names for {tag}");
    }
}

/// Resolve a tag to a checkout directory. The clone at /tmp/opencode
/// keeps per-tag worktrees under /tmp/opencode/opencode (tags v2.0.0 –
/// v2.6.7); if only one checkout exists, `.git/HEAD` is consulted.
/// Skips the test when the tag is not checked out.
fn checkout_tag(repo: &std::path::Path, tag: &str) -> PathBuf {
    let direct = repo.join(tag);
    if direct.is_dir() {
        return direct;
    }
    // Fall back to the main checkout when it already points at the tag.
    let head = std::fs::read_to_string(repo.join(".git/HEAD")).unwrap_or_default();
    if head.contains(tag) {
        return repo.to_path_buf();
    }
    panic!("tag {tag} is not checked out under {}; create a worktree first", repo.display());
}
```

> Before running: ensure per-tag checkouts exist (`git -C /tmp/opencode/opencode worktree add /tmp/opencode/opencode/v2.0.0 v2.0.0` etc. for v2.0.0, v2.3.0, v2.6.7) — do this once manually; the test itself never mutates the clone. If the events lists in testdata still contain the FP words (at, base64, …), filter them in the test with `analyzer::templates::opencode_host::EXCLUDED_EVENT_NAMES` before comparing — check the actual file contents first and match whatever convention makes the comparison exact.

**Verify:** `cargo test -p analyzer --test plugins_corpus`
**Commit:** `test(analyzer): hook-pass corpus over official plugins and per-tag host lists`

### Task 5.3: Golden regression (micode fixture)
**File:** `crates/analyzer/tests/golden.rs` (ported from `app/src/adapters/opencode/golden.rs`; fixture dir moved to `crates/analyzer/fixtures/micode/` in task 4.5)
**Test:** itself
**Depends:** 2.6, 4.5

Port `app/src/adapters/opencode/golden.rs` to `crates/analyzer/tests/golden.rs`: same assertions, path to the fixture changed to `PathBuf::from(env!("CARGO_MANIFEST_DIR")).join("fixtures/micode")`, adapter constructed as `analyzer::opencode::OpenCodeAdapter`. The golden snapshot must be byte-identical to the pre-move output — this proves the template-driven scanner reproduces the hardcoded scanner exactly.

**Verify:** `cargo test -p analyzer --test golden`
**Commit:** `test(analyzer): port micode golden test to analyzer crate`

---

## Final Verification (after all batches, from harness-atlas root)

```bash
cargo test              # whole workspace
cargo check             # no warnings introduced
APP_SKIP_FRONTEND_BUILD=1 cargo check   # backend-only iteration check
cd app/ui && bun test   # frontend tests
```

Success criteria:
1. `crates/analyzer` compiles standalone with zero `harness-atlas`/app dependencies and no DB/IO beyond the Adapter-provided file tree.
2. The three duplicated opencode knowledge copies are gone: scanner constants live only in `templates/opencode_plugin.rs`, `extract_block` only in `analyzer::extract`, entry candidates only in `analyzer::resolve`.
3. Golden micode test passes unchanged (scanner parity).
4. Corpus test passes against the 4 official plugins (SDK range + hook events) and the 3 per-tag host lists.
5. Compat engine reproduces the design's lifecycle examples (rename → partial, removed → incompatible, collision → note).
6. Compat API + UI panel render a real report end-to-end.
