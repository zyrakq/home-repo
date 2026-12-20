---
date: 2026-12-20
topic: "harness-atlas analyzer crate: platform-agnostic plugin-analysis core + declarative opencode templates"
status: validated
---

# Analyzer Crate: Plugin-Analysis Core + Declarative Platform Templates

## Problem Statement

harness-atlas currently analyzes agent-harness plugin anatomy (snapshots, components,
edges, diffs, version timeline), but the analysis core is entangled with the app:
storage, API, UI, and the import pipeline all live in one crate, and every piece of
opencode-specific knowledge is hardcoded in Rust — in three duplicated places
(`adapters/`, `api/source.rs` re-declares `ENTRY_CANDIDATES` and `extract_block`,
and the importer carries its own copy of detection logic).

We now want a capability atlas cannot express: **plugin-vs-opencode-version
compatibility display, including partial compatibility** ("this plugin works on
v2.6.7, works partially on v2.3.0 — these two hook events don't exist there, and its
SDK range excludes v2.0.x"). This requires three things atlas doesn't have:

- a **plugin surface** (which hook events, tools, config keys a plugin actually
  touches — today's hook extraction is dead for V2: it looks for a `hooks/`
  directory, while V2 plugins register hooks as string literals in `setup` code);
- a **host surface per opencode version** (which builtin tools, hook events, config
  keys exist at a given tag);
- a **structural diff** of the two, since opencode has no runtime host-version
  gate — the only declared-target signal is the `@opencode/plugin`
  peerDependencies range, which atlas never parses.

More platforms beyond opencode are expected in the future, so the analysis core
must be platform-agnostic and platform knowledge must be **declarative data**
("templates"), not code.

## Constraints

- **Design-first.** This document is the deliverable of the brainstorm phase.
  Implementation (planner/executor) starts only on explicit user approval.
- **Scope: opencode V2 line only** (tags `v2.0.0`+). The V1 line (`github-v1.*`)
  is out of scope — different plugin architecture, dead line, YAGNI.
- **Crate placement: workspace member inside harness-atlas** (decided). The repo
  is already a Cargo workspace (`members = ["app"]`); a separate repo is a later
  extraction if the crate outgrows atlas.
- **Zero atlas-app dependencies in the crate.** Verified: `model/mod.rs`,
  `extract.rs`, `resolve.rs`, `diff/mod.rs` are already pure; the Adapter trait is
  the boundary. Mechanical split cost is low (~8 rewire points in the app).
- **Templates are declarative data.** Adding a platform must not require touching
  core code. All opencode knowledge moves out of Rust logic into template data.
- **Extraction must work across the whole V2 line.** Verified: monorepo layout
  (`packages/core`, `packages/schema`, `packages/plugin`) is unchanged from
  v2.0.0 through v2.6.7, and the grep patterns below produce correct results at
  every checked tag.
- **Compatibility is structural, not declared.** No runtime gate exists in
  opencode; verdicts come from surface diffs. The peerDependencies range is the
  only "declared target" input and is treated as one facet among several.
- Atlas remains the store/UI/importer; the crate is a pure analysis library plus
  template data. Archive/git IO stays behind the Adapter boundary.

## Approach

**Extract and templatize** — three moves:

1. **Move the pure core** (model, diff engine, extraction/resolve machinery,
   Adapter trait) from `app/src` into a new workspace crate, unchanged.
2. **Convert hardcoded opencode knowledge into two declarative templates:**
   - *opencode plugin-analysis template* — detection markers, entry candidates,
     kind descriptors, extraction passes; supersedes the three duplicated
     hardcoded copies in the app;
   - *opencode host-surface template* — source paths and extraction patterns per
     surface facet, run against a checked-out opencode tag.
3. **Add the missing extraction passes** to the plugin template: hook event names
   (string literals in `setup` code, per hook domain) and the SDK dependency range
   (`package.json` peerDependencies on `@opencode/plugin`).

On top of the crate sits a **compatibility engine**: a pure function of
(PluginSurface, HostSurface) → verdict with per-feature detail, plus lifecycle
derivation (added/removed/renamed per feature) from adjacent-tag host-surface
diffs. The opencode repo itself is imported into atlas as a regular project via
the existing ingestion machinery (the versions table already sorts tags
semantically), so host surfaces are just per-version data in the store.

**Alternatives considered and rejected:**

- *Keep everything in the atlas app, just add the new passes* — duplicates the
  hardcoded knowledge even further, no path to multi-platform, `api/source.rs`
  keeps drifting from `adapters/`.
- *Rewrite around a new generic "plugin analyzer" abstraction* — the existing
  model/diff are sound and verified pure; a rewrite buys nothing. YAGI.

## Architecture

Two layers, one boundary:

- **`crates/analyzer` (new)** — pure library:
  - `model/` — Snapshot, Component, Edge (moved as-is);
  - `diff/` — diff engine (moved as-is);
  - `extract/` — pass-based extraction framework + entry resolution
    (moved, generalized to be template-driven);
  - `adapter/` — Adapter trait: how the host app hands the crate a file tree
    (git checkout, archive, directory — atlas decides);
  - `template/` — template schema + registry + the two opencode templates
    (data);
  - `compat/` — surface model, verdict engine, lifecycle derivation.
- **`app` (existing atlas)** — storage, API, UI, import. Consumes the crate:
  the opencode adapter shrinks to a thin Adapter impl + template reference;
  `importer/jobs.rs` and `api/source.rs` rewire onto the crate's public API
  (~8 rewire points, eliminating all three knowledge duplicates).

New data model pieces (crate-owned, atlas-stored):

- **PluginSurface** — extracted per plugin version: hook event names grouped by
  domain (session/tool/shell/permission/push/aisdk), registered tools (incl.
  collisions with builtins — last-wins in opencode, worth flagging), commands,
  agents, skills, MCP servers, config keys touched, entry exports used
  (server/tui/rpc/gui), SDK dependency range, plugin id.
- **HostSurface** — extracted per opencode tag: builtin tools (simple names +
  namespace groups), hook/event names, config keys, conditional tools with their
  conditions, plugin-browser tools.
- **CompatibilityReport** — per (plugin version, host version): per-facet
  satisfaction lists (satisfied / missing / extra / unknown) + aggregate verdict.

## Components

### Extraction framework (core)

A **pass** is the unit of extraction: selector (path globs) + pattern(s) +
exclusion list + normalization + output mapping. The framework runs passes over
an Adapter-provided file tree and collects results with per-pass diagnostics.
Everything pass-specific lives in template data; the framework knows nothing
about opencode.

### Template schema (the declarative format)

The heart of the design. A template is a named, versioned bundle:

- *plugin-analysis template*: detection (marker dirs/files), entry resolution
  (export names → candidate files), kind descriptors (the current 8 kinds), and
  the pass list per kind;
- *host-surface template*: facets (tools, events, config, conditional tools,
  browser tools), each with selectors, patterns, exclusions, normalization
  (e.g. namespace grouping for tools).

Template revision is recorded in every snapshot produced from it, so a template
update allows deterministic re-extraction of stored versions.

### opencode plugin template

Carries over today's extraction (markers, `package.json` exports entries,
tools/agents/commands/skills/MCP layouts) and adds:

- **hook-event-name pass** — V2 plugins register hooks in `setup` code with
  event names as string literals, per domain. Corpus for validation: the 4
  official plugins in `packages/plugins/*` of the opencode monorepo.
- **SDK-range pass** — parse the `@opencode/plugin` entry from peerDependencies
  (e.g. `^2.0.27 || ^0.0.0-dev`). Since all monorepo packages share one version
  bumped per release (tag == package version), this range maps directly onto
  host tags.

### opencode host template

Facets with the source-verified patterns (stable v2.0.0 → v2.6.7):

- **tools**: `export const name = "` in `packages/core/src/tool/plugin/`, plus
  namespace declarations for grouped tools. Observed drift: 12 names / 1
  namespace at v2.0.0 → 14 / 1 at v2.3.0 → 19 / 4 at v2.6.7 (added todowrite,
  cancel, classify, request_secret, wait, generate_video; renamed
  experimental_image_generate → generate_image; namespaces gained
  opencode.session, automation, machine).
- **events**: `type: "` string literals in `packages/schema/src`, with a
  false-positive exclusion list (known so far: at, base64, code, cron, every,
  in, object, prompt, shell, tool, event). Raw counts 116 → 129 → 140 across the
  three reference tags; real churn includes removals and renames (question.*
  gone after v2.0.0; session.compacted gone; session.permissions.updated →
  session.permissions; session.asset.* and experimental.space.* added).
- **config keys**: top-level keys from the Info class in
  `packages/schema/src/config.ts` (present at all tags, 143 → 145 → 163 lines,
  ~32 keys at HEAD).
- **conditional tools**: from `packages/core/src/plugin/internal.ts` — tools
  gated on flags/features (automation flag, sqlite_fts session-search,
  environment.local cross-session). Represented with condition metadata so the
  compatibility engine can say "available only if X".
- **browser tools**: `browser` / `wait` from `packages/plugin-browser` in the
  same monorepo.

### Compatibility engine (core)

Pure set-logic per facet: plugin-required features vs host-available at the tag.

- **Verdicts**: *full* (everything satisfied), *partial* (some facets satisfied —
  list exactly what's missing and since which version), *incompatible* (core
  contract unmet: entry export missing at that tag, or SDK range excludes the
  version).
- **Never guesses**: a feature the host template can't classify is reported as
  *unknown*, not silently compatible.
- **Lifecycle derivation**: adjacent-tag host-surface diffs produce
  added/removed/renamed lists per feature (rename detection: same facet, similar
  name, one removed + one added between neighbors — e.g.
  experimental_image_generate → generate_image between v2.3.0 and v2.6.7).
- **Range check**: peerDependencies range vs host version is one facet; a range
  miss downgrades the verdict but the per-feature detail still shows what
  structurally works (partial, not binary).

### Atlas integration (app side)

- Importer gains a "host project" flavor: the opencode repo is a regular project;
  on tag import, the host template runs and a HostSurface is stored per version.
- API/UI: compatibility endpoints + a view for plugin version × host version
  (detail panel first; matrix later if needed).
- `api/source.rs` and `importer/jobs.rs` drop their duplicated knowledge and call
  the crate.

## Data Flow

1. **Host side**: opencode git repo imported as a regular atlas project →
   per tag: Adapter provides the file tree → host template passes run →
   HostSurface snapshot → atlas store, keyed by version.
2. **Plugin side** (existing flow, extended): plugin repo import → plugin
   template (incl. the two new passes) → Snapshot + PluginSurface → store.
3. **Query**: plugin version + host version selected → compatibility engine
   loads both surfaces → per-facet diff → CompatibilityReport → API → UI.
4. **Lifecycle**: adjacent host tags → facet diffs → per-feature
   added/removed/renamed → surfaced on the version timeline.
5. **Template bump**: template revision changes → affected stored versions can
   be re-extracted deterministically from source.

## Error Handling

- **Best-effort passes with diagnostics**: each pass reports match counts,
  filtered false positives, and parse failures; a failing pass degrades only its
  facet, never aborts the snapshot.
- **Extraction warnings surfaced**: unknown structures are logged with context
  (path, pattern) and shown in the atlas UI as warnings on the version.
- **False positives are data fixes**: exclusion lists live in template data; a
  new non-event `type: "..."` literal is a template update + re-extract, not a
  code change.
- **Template versioning**: snapshots record template revision; stale snapshots
  are detectable and re-extractable.
- **Compatibility never silently passes**: unknown features are explicit
  "unknown" entries in the report.

## Testing Strategy

- **Golden fixtures**: the existing micode fixture (regression for current
  extraction) plus the 4 official plugins (`packages/plugins/*`) as the corpus
  for the new hook-event pass, with expected outputs recorded in crate testdata.
- **Per-tag host extraction regression**: expected lists captured for
  v2.0.0 / v2.3.0 / v2.6.7 during research (tools 12/14/19 names, events
  116/129/140 raw strings, config.ts line counts) become testdata; extraction at
  those tags must reproduce them exactly.
- **Compatibility unit tests**: synthetic plugin/host pairs covering full /
  partial / incompatible; the real rename case (experimental_image_generate →
  generate_image); the real removal case (question.* events after v2.0.0); SDK
  range miss with structurally-working features (partial verdict).
- **Cross-check source**: opencode CHANGELOG.md names tool/hook additions per
  version — used as a corroborating spot-check in tests, not as primary data.
- **Crate purity**: all of the above runs as fast unit tests with no database;
  atlas-side integration tests cover only the store/API rewiring.

## Open Questions

1. **Crate name** — `analyzer` as a placeholder; alternatives (`harness-analyzer`,
   `platform-analyzer`) — decide at implementation, cosmetic.
2. **Template storage format** — typed Rust const data (compile-time checked,
   zero parsing) vs data files embedded via rust-embed (already a workspace dep).
   Lean: typed const data first; external files only when non-Rust consumers
   appear.
3. **Conditional tools representation** — tool entries with condition metadata
   vs a separate facet. Lean: condition metadata on the tool entry.
4. **Rename detection** — adjacent-diff heuristic vs CHANGELOG parsing.
   Lean: adjacent-diff first; CHANGELOG as test corroboration only.
5. **Tool-collision semantics** — a plugin re-registering a builtin tool name
   (last-wins in opencode): info note vs warning in the report. Lean: info note.
6. **HostSurface storage in atlas** — new table vs reuse of snapshot tables with
   a kind flag. Lean: new table (different shape from plugin snapshots).
7. **Compatibility UI shape** — per-pair detail panel vs matrix. Lean: detail
   panel first; matrix as a follow-up design if wanted.
