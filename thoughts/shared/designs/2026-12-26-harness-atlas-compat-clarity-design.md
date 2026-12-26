---
date: 2026-12-26
topic: "Harness-atlas compat panel: honest semantics + self-explanatory UI"
status: validated
---

# Problem Statement

The compat panel in harness-atlas (app/ui, `compat-panel.ts`) is not self-explanatory. The user pasted its output and could not understand it:

- Facet headings render raw API keys (`tools`, `events`, `config`, `conditionalTools`, `browserTools`) — never localized, no hover tooltips.
- The verdict "Incompatible" (Несовместимая) carries no explanation of what incompatibility means or what caused it.
- Lists of names under facets (e.g. 15 names under `events`, `pickOne` under `tools`) have no labels saying what they are.

Investigation revealed the problem is worse than presentation: **part of the displayed data is false**.

1. **Events facet compares disjoint name domains.** The plugin template names hooks by file stems under `hooks/` (kebab-case feature names, e.g. `token-aware-truncation`). The host surface lists bus event discriminants (dotted names, e.g. `session.start`). These domains never intersect, so any plugin with hooks gets `events = Incompatible` with every hook stem listed as "missing". All 15 names in the user's paste are false positives.
2. **Plugin's own tools are flagged as missing.** A plugin-defined tool does not need to exist in the host — defining new tools is the point of a plugin. Only name collisions (already emitted as notes) and *broken extensions* (name present in an older host, gone from the current one) are meaningful signals.
3. **Tool extraction scans non-code files.** The tool regex facet (`TOOL_EXPORT`) has an empty path filter and no extension filter; `.mindmodel/` documentation is not skipped. The scanner extracted `pickOne` from a markdown code example (`.mindmodel/stack/backend.md`) and reported it as a real tool.
4. **Vacuous facets render as "Full".** The plugin template has no `config` / `conditional-tool` / `browser-tool` facets, so those compat facets always have zero referenced names and always render a green "Full" badge — an empty claim.

# Constraints

- All changes grounded in actual source; no speculative features.
- Implementation commits go to the harness-atlas repo only; no pushes without explicit user decision.
- Backend (Rust analyzer) is in scope this cycle; `cargo test` must pass from the harness-atlas repo root.
- UI: `bun test` + `bun run build` green from `app/ui`; i18n flow is `bun i18n:extract`, fill `<target>` in `xliff/ru.xlf`, build regenerates locales.
- Tooltip idiom: the codebase has no custom tooltip component; native `title` attributes (paired with `aria-label` where the element is an icon-only control) are the established pattern.
- The micode golden snapshot legitimately changes (new event components; the pickOne false positive disappears) and must be regenerated, not hand-edited.
- Existing rename machinery (older/newer host tag diff, `derive_renames`, `derive_token_renames`) must be reused, not duplicated.

# Approach

One cycle, two halves: **make the data honest, then make it legible.**

Fixing only the UI was rejected because tooltips would explain false data — the user's confusion is caused primarily by the data itself. Fixing only the backend was rejected because even honest verdicts (Full/Partial/Incompatible, missing/renamed lists) are unexplained jargon without labels and tooltips.

Backend (crates/analyzer):

- **New plugin facet kind `event`.** Plugins reference host bus events through `event.type === "…"` / `!==` comparisons (grounded: 12 occurrences in the micode fixture across the entry file and 6 hook modules; unique events `session.deleted`, `message.updated`, `session.error`). A new regex facet extracts these comparison operands from code files. The compat `referenced_names` map changes `events → hook` to `events → event`.
- **Honest tools semantics.** A plugin tool name absent from the current host is *new*, not missing. A name counts as missing only if it existed in the older host surface and is gone from the current one (broken extension). Without an older tag, the tools facet is always Full. Collisions continue to produce notes.
- **Code-files-only regex scanning.** Regex facets apply only to source files (extension allowlist), eliminating documentation false positives like pickOne. DirStem/Markdown/JsonFile facets are unaffected.
- **`FacetCompat.referencedCount`.** New serialized field (camelCase) so the UI can distinguish "everything matches" from "nothing to compare".

UI (app/ui, compat-panel.ts):

- Localized facet display names with `title` tooltips explaining what each facet compares.
- Verdict badges (overall + per-facet) get `title` tooltips: Full = every referenced name exists in the host; Partial = missing names are renames of adjacent-tag host names; Incompatible = missing names with no rename successor. `ui-badge` gains an optional `title` property (precedent: `ui-select` option.title).
- Chip group labels: "Missing from host:" and "Renamed:" (rendered as from → to).
- Vacuous facets (referencedCount = 0) render a neutral "No references found" line instead of a green Full badge.
- A "Notes" heading before the notes list.
- Fill the missing Russian target for the existing hint "Designate a host project to check compatibility." in `xliff/ru.xlf`.

Rejected alternatives:

- *UI-only clarity pass* — would explain false data; rejected.
- *Drop the events facet entirely* — event references are cheap and grounded to extract; rejected.
- *Add a host hook surface* (for dotted `experimental.*` config keys like `experimental.chat.system.transform`) — real references exist, but the host template has no hook facet to compare against; out of scope, follow-up.

# Architecture

No new services or endpoints. Changes are confined to:

- `crates/analyzer/src/templates/opencode_plugin.rs` — new `event` facet (regex on `event.type` comparisons), metadata (icon/colour/order) consistent with other kinds.
- `crates/analyzer/src/templates/opencode_host.rs` — unchanged (host event surface already exists).
- `crates/analyzer/src/compat.rs` — referenced_names map change, tools missing rule, `referencedCount` field.
- The scanner's regex-facet file selection (where path_filter/extension filtering is applied) — code-file allowlist.
- `app/ui/src/shared/types/atlas.ts` — wire types gain `referencedCount`.
- `app/ui/src/shared/components/ui-badge.ts` — optional `title` property.
- `app/ui/src/features/versions/components/compat-panel.ts` — presentation changes.
- `app/ui/xliff/ru.xlf` — new targets.

# Components

**Analyzer — plugin event facet.** Regex facet matching `event.type` comparison operands (string literals compared with `===` / `!==`). Applies to code files only. Names land in the snapshot as components of kind `event`, which also makes them visible in the graph/anatomy views.

**Analyzer — compat check.**

- `referenced_names`: events → kind `event` (was `hook`).
- Tools: missing = (plugin tool names ∩ older-host tool names) − current-host tool names. New tools and collisions do not lower the verdict.
- Every facet's `FacetCompat` carries `referencedCount` = number of referenced names.
- Verdict rules per facet are otherwise unchanged: missing+renamed empty → Full; renamed non-empty → Partial; otherwise Incompatible.

**UI — compat panel.**

- Facet heading: localized display name + `title` tooltip ("Names the plugin references that the host must provide" style, per facet).
- Verdict badges: tooltip with the verdict meaning (same text for overall and per-facet badges).
- Missing chips under a "Missing from host:" label; renamed entries under "Renamed:" as from → to.
- referencedCount = 0 → neutral "No references found" (no verdict badge).
- Notes get a "Notes" heading.
- `ui-badge` optional `title` passthrough.

# Data Flow

Plugin repo scan → snapshot components (tools from code files only; new `event` components from `event.type` comparisons; hooks still DirStem for anatomy) → compat request (host project + current tag + optional older tag) → compat check against host surfaces (older surface used for lifecycle of tool names) → `CompatReport { verdict, sdkRange, facets: [{ facet, verdict, missing, renamed, referencedCount }], notes }` → compat panel renders with localized names, labels, and tooltips.

# Error Handling

- Unknown facet keys (future backend additions) render with the raw key as heading and no tooltip — graceful fallback.
- Missing `referencedCount` in a response (defensive; UI and backend ship together) is treated as "unknown" and the facet renders as today (verdict badge, no neutral line).
- Scanner extension filtering must not silently drop legitimate tools: the micode fixture's `look_at` tool (real `.ts` file) must still be extracted — covered by the golden test.
- No host or no tags selected: existing hint flow unchanged (including the newly translated Russian hint).

# Testing Strategy

- **Rust (from harness-atlas repo root):** unit tests for the new event facet regex (matches `event.type === "…"` / `!==`, ignores non-comparison occurrences, code files only); compat tests updated — events facet now uses event components; tools facet Full without older tag, missing only for older∩plugin−current; `referencedCount` serialized. Golden micode snapshot regenerated (new event components `session.deleted`, `message.updated`, `session.error`; pickOne gone).
- **UI (from app/ui):** compat-panel tests — facet headings localized with title attributes; verdict badge titles; chip group labels; vacuous facet renders "No references found"; notes heading; ui-badge title passthrough. `bun test` + `bun run build` green.
- **i18n:** `bun i18n:extract` after source changes; fill new `<target>` entries (facet names, tooltips, labels, "Designate a host project…") in `xliff/ru.xlf`; build regenerates locales; no missing-translation warnings.

# Open Questions

- Host event surface residual false positives (the `type: "…"` regex with an 11-word exclusion list may capture non-event discriminants) — follow-up hardening, not this cycle.
- Host hook surface for `experimental.*` config keys — follow-up.
- Whether hook file stems should additionally surface in the compat panel as informational (not verdict-affecting) data — deferred until the honest events facet ships.
