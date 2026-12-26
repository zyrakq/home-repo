---
date: 2026-12-26
topic: "Harness-atlas compat panel: hook attachment points"
status: draft
---

# Problem Statement

The compat panel's Hooks section is dishonest. It captures hook **file stems**
from the plugin's `src/hooks/` directory and compares them against host bus
event names — two namespaces that can never match. Every hook file therefore
renders as "missing in host" (the user demonstrated this with a 15-name
false-positive list produced by the pre-`671bde8` backend).

The authoritative semantics (user's rule): a plugin attaches to the host
through **attachment points** — named hook registrations («заголовки»). If the
plugin's attachment points are all supported by the host, hooks are
compatible; if any point has no host support, the hooks are incompatible.
Plugin-defined hooks are never expected in the host.

Additionally, three panel sections (Configuration, Conditional tools, Browser
tools) are dead: the host side captures names for them, but the plugin side
never did — they always render "No references found".

# Constraints

- Grounded capture only: every regex must match formats verified in actual
  source (current micode, tt3 v0.12.1 snapshot, opencode v2.0.32 and v2.6.7
  trees). Nothing invented.
- OpenCode V2 only (opencode skill policy): https://opencode.ai/docs/ is the
  truth source. V1 hook-map keys are NOT attachment points — V2 reads
  `id`/`setup()` and ignores the `server()` export, so V1 keys attach nothing
  on a V2 host unless the plugin itself bridges them via `.hook()` calls.
- Literal-only capture: dynamic registrations (`hook(kind)` with a variable)
  are missed. Accepted, documented limitation.
- Plain-Russian panel labels, approved by the user: «Точки подключения»
  (hooks), «События хоста» (events), «Инструменты плагина» (tools).
- Verification gates: `cargo test` from the harness-atlas root; `bun test` +
  `bun run build` from `app/ui`; `bun i18n:extract` then fill `<target>` in
  `xliff/ru.xlf` (no new unfilled units).
- Conventional commits in harness-atlas (`feat(analyzer):` / `feat(ui):`);
  implementation commits only in harness-atlas; no pushes without explicit
  user decision.
- Execution is gated: the plan is shown to the user; implementation starts
  only after their explicit OK.

# Approach

Chosen: capture attachment points on both sides and compare them as sets.

- **Plugin side** — scan plugin source files for literal `.hook("<name>")`
  calls. Derive the domain from the receiver chain's last segment:
  - `ctx.session.hook("prompt")` → `session.prompt`
  - `host.tool.hook("execute.after")` → `tool.execute.after`
  - `ctx.experimental.push.hook("send")` → `push.send`
  - `ctx.permission.hook("evaluate")` → `permission.evaluate`
  The capture is receiver-agnostic (any `X(.Y)*.hook("name")`): `ctx.*` covers
  the current micode bridge (`src/v2/hooks.js`), `host.*` covers the tt3
  v0.12.1 bridge (`src/host/v2.ts`).
- **Host side** — parse the canonical hook declarations: member names of
  `export interface <Domain>Hooks` in
  `packages/plugin/src/effect/{session,tool,permission,shell,push,aisdk}.ts`.
  The host registry (`packages/core/src/plugin/hooks.ts`: `Domains` interface
  lists exactly aisdk/session/permission/push/shell/tool; `register(domain,
  name)` types `name` as `keyof Domains[Domain]`) accepts exactly these
  members — the interfaces ARE the host's supported attachment points. This
  source is complete (it includes hooks triggered via dynamic names, e.g.
  session context/compaction/generate/title, which `MESSAGE_HOOKS` in
  hooks.ts confirms) and stable (identical format verified in v2.0.32 and
  v2.6.7). Domain comes from the file name; quotes are stripped from member
  names (`"execute.before"` → `execute.before`).
- **Compat rule** — plugin attachment points ⊆ host attachment points. A
  missing point renders as «Не поддерживается хостом».
- **Dead sections** — removed end-to-end: panel sections, compat facet
  entries, and the host facets (config, conditional-tool, browser-tool) that
  only fed them.

Rejected alternatives:

- Host capture via `hooks.trigger("<domain>", "<name>")` call sites — the
  session context/compaction/generate/title triggers pass a dynamic `name`
  variable, so literal capture would miss exactly the points tt3 uses and
  produce false incompatibility.
- Treating V1 hook-map keys (micode `core.ts` object keys like
  `"chat.message"`) as attachment points — official docs state V2 ignores the
  `server()` export; those keys attach nothing on a V2 host. Only the
  bridge's `.hook()` calls attach.
- Implementing plugin-side capture for the three dead facets — user decision:
  remove now; revisit only if real capture is ever needed.

# Architecture

The analyzer keeps its current shape; one facet changes meaning, one facet is
added, three host facets are removed.

- Plugin scan: attachment-point components (kind `hook`, name `domain.name`,
  source file/line of the `.hook()` call) stored in the snapshot.
- Host scan: `hook` facet rows in `host_surfaces` (names = `domain.name` from
  the `<Domain>Hooks` interfaces), upserted by the importer as today.
- Compat: per-facet name-set comparison; hooks facet = plugin points vs host
  points, subset check.
- UI panel: three sections — «Точки подключения», «События хоста»,
  «Инструменты плагина».

Internal facet kind stays `hook` (both plugin component kind and host surface
kind) to avoid schema churn; only the capture rules and labels change.

# Components

- `crates/analyzer/src/templates/opencode_plugin.rs` — replace the DirStem
  `"hooks"` facet with the content-based attachment-point facet (literal
  `.hook("name")` + receiver-domain derivation).
- `crates/analyzer/src/templates/opencode_host.rs` — new `hook` facet
  capturing `<Domain>Hooks` interface members from
  `packages/plugin/src/effect/*.ts`; remove the config, conditional-tool and
  browser-tool facets.
- `crates/analyzer/src/compat.rs` — `facet_lists`: the hooks entry compares
  plugin attachment points against the host `hook` surface; drop the
  config/conditionalTools/browserTools entries.
- `crates/analyzer/src/scanner.rs` — remove the hooks-dir file-stem rule
  (its output fed the dishonest facet). Hook source files remain ordinary
  files in the snapshot anatomy.
- `app/ui/src/features/versions/components/compat-panel.ts` — three sections
  with plain-Russian labels; remove the dead sections and their vacuous
  branches; missing-points chip wording «Не поддерживается хостом:».
- `app/ui/xliff/ru.xlf` — new/updated ru strings via `bun i18n:extract`,
  `<target>` filled.

# Data Flow

1. Plugin import job scans the tree → attachment points extracted from
   `.hook()` calls → components in the snapshot.
2. Host import job scans the opencode tree → `hook` facet names from the
   `<Domain>Hooks` interfaces → `host_surfaces` upsert.
3. Compat request → `facet_lists` builds per-facet (plugin names, host
   names) → subset check for hooks.
4. Panel renders: supported points as present; missing points as «Не
   поддерживается хостом»; empty plugin side → honest "no attachment points
   found" (vacuous branch), never "missing in host".
5. Already-stored host scans lack the `hook` facet until rescanned — the
   panel shows an empty host list for them; a host rescan populates it (same
   rescan requirement the events fix already has).

# Error Handling

- No `.hook()` calls found in the plugin → empty facet list → honest vacuous
  panel state.
- Host tree without `packages/plugin/src/effect/` → empty hook surface;
  compat then reports every plugin point as unsupported — visible and
  honest, not a crash.
- Domain file missing (e.g. no `push.ts` in v2.0.32) → no hooks of that
  domain; correct, `push.send` is genuinely unsupported there.
- Quoted member names captured with quotes stripped; bare identifiers
  as-is.
- Dynamic `hook(kind)` calls silently not captured — documented limitation
  (code comment + this doc).

# Testing Strategy

Rust unit tests for both captures:

- Plugin capture: `ctx.session.hook("prompt")`, `host.tool.hook(
  "execute.after")`, `ctx.experimental.push.hook("send")`, quoted dotted
  names, several calls per file; dynamic `hook(kind)` NOT captured.
- Host capture: SessionHooks v2.6.7 (16 members incl. quoted dotted names),
  SessionHooks v2.0.32 (12 members, no `fork`), ToolHooks
  (`execute.before`/`execute.after`), missing `push.ts` → empty push domain.

Expected host surfaces (test fixtures):

- v2.6.7 — session: fork, prompt, context, compaction, generate, title,
  experimental.model.resolve, model.request, http.request, http.response,
  experimental.ws.handshake, experimental.ws.send, experimental.ws.receive,
  retry, experimental.step, experimental.idle; tool: execute.before,
  execute.after; permission: evaluate; shell: create.before; push: send;
  aisdk: sdk, language (aisdk per official docs examples; verify members in
  implementation).
- v2.0.32 — session: prompt, context, compaction, generate, title,
  model.request, http.request, http.response, experimental.ws.handshake,
  experimental.ws.send, experimental.ws.receive, retry; tool:
  execute.before, execute.after; permission/shell/aisdk as in docs; no push.

Fixture/compat tests:

- tt3 v0.12.1 snapshot → attachment points {session.prompt, session.context,
  session.compaction, tool.execute.after}; all present in the v2.6.7 surface
  → compatible.
- Current micode → {session.prompt, session.compaction, tool.execute.after,
  permission.evaluate} (dynamic context/generate registrations missed — the
  documented limitation, asserted in the test).
- A fabricated unsupported point → «Не поддерживается хостом» verdict path.

Gates: `cargo test` from the repo root; `bun test` + `bun run build` from
`app/ui`; `bun i18n:extract` then fill `<target>` in `xliff/ru.xlf`.

# Open Questions

None blocking. Known separate follow-ups, out of scope here: host event
surface residual FPs from the `type: "…"` regex; `experimental.*` config
keys; pre-existing unfilled ru `<target>` units.

# Source Evidence

- Official V2 plugin API: https://opencode.ai/docs/build/plugins/server —
  `await ctx.<domain>.hook("<name>", callback, options?)`; V1/V2 dual export
  ignores `server()`.
- Host registry: `packages/core/src/plugin/hooks.ts` — `Domains`
  {aisdk, session, permission, push, shell, tool} (:15-22), key
  `${domain}.${name}` (:73), `MESSAGE_HOOKS` {context, compaction, generate,
  title} (:36).
- Host declarations: v2.6.7 `packages/plugin/src/effect/session.ts:223-240`
  (SessionHooks), `tool.ts:25-54` (ToolHooks); v2.0.32 `session.ts:138-151`.
  Both trees also have permission.ts / shell.ts / aisdk.ts; only v2.6.7 has
  push.ts.
- micode bridge (current, v0.11.0-v2): `src/v2/hooks.js:42` prompt, `:122`
  compaction, `:141` tool execute.after, `:64` dynamic kind (missed);
  `src/v2/permissions.js:44` permission evaluate; `src/v2/plugin.js:73/99`.
- tt3 v0.12.1 bridge: `src/host/v2.ts:467` prompt, `:470` context, `:471`
  compaction, `:490` tool execute.after (receiver `host.*`).
