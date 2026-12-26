---
date: 2026-12-26
topic: "harness-atlas compat panel collapse toggle"
status: validated
---

# Compat Panel Collapse Toggle — Design

## Problem Statement

Since the previous cycle the compat panel is always rendered when a version
is in focus. It cannot be hidden, so a secondary feature permanently occupies
layout space. Users who do not care about compatibility have no way to
reclaim it. The original discoverability bug (panel unreachable outside
compare mode) must not regress: a collapsed panel still shows its header.

## Constraints

- `compat-panel.ts` is the only production file changed. `atlas-page.ts` and
  `atlas.controller.ts` are untouched: the controller is not involved in
  compat at all, and the page's focus-version gate plus the `.with-compat`
  grid (compat row is `auto`) already work for any panel height.
- No native `<details>` — the repo has zero usages; follow the
  locale-switcher chevron-button idiom instead.
- Persistence follows the source-viewer zoom pattern (inline try/catch; no
  shared storage helper exists in the repo).
- New i18n strings require manual `bun i18n:extract` from `app/ui` plus
  filling targets in the xliff files; `i18n:build` runs automatically via
  `pre-build`.
- `bun test` and `bun run build` green from `app/ui`; cargo untouched; all
  file contents and commit messages in English; commits land in the
  harness-atlas repo only; no pushes.

## Approach

Chosen: component-owned collapse state inside `compat-panel.ts`.

- The panel already owns its fetch state; the controller never touches compat.
  Putting collapse in the controller would drag a panel-local UI preference
  into shared page state for no benefit and with no persistence story.
- The page needs zero changes: the panel element stays mounted whenever a
  version is in focus; only its internal content is conditionally rendered.

Rejected alternatives:

- Page-level header wrapper in `atlas-page.ts` — splits the panel's header
  from its content and duplicates chrome (the `.compat` container already
  draws the border).
- Controller field + `togglePanel`-style action — wrong owner (see above).
- Native `<details>` — no precedent in the repo, weaker styling control.

## Architecture

`compat-panel.ts` gains:

- A permanent header row hoisted to the render root: the title
  `msg('Compatibility')` plus a chevron toggle button. Always visible in
  every state branch (loading, error, not-found, hint, full report).
- The existing header middle content (tag select, verdict badge, sdk range)
  renders on the same row only in the full-report branch — the expanded
  appearance is unchanged.
- A `collapsed` boolean, default `false` (expanded). Everything below the
  header row, in every state branch, renders only when expanded.
- Persistence: localStorage key `atlas-compat-collapsed` following the zoom
  pattern — restore in `connectedCallback` with try/catch and an
  invalid-value fallback to expanded; best-effort save on toggle with
  `console.warn` on failure.
- Fetching continues regardless of collapse state (no skip/cache logic —
  YAGNI; the API is local and cheap).

## Components

- `compat-panel.ts` — all production changes: the `collapsed` state field,
  restore/save helpers, the toggle handler, the hoisted header markup, the
  conditional content rendering, and the chevron button mirroring the
  locale-switcher idiom (`aria-expanded`, `ui-icon` chevron-up/chevron-down).
- The panel's test file — new tests per the strategy below.
- xliff targets — one new string (the chevron button aria-label), extraction
  and target filling following the previous cycle's locale commit precedent.
- `atlas-page.ts`, `atlas.controller.ts` — explicitly unchanged.

## Data Flow

1. Panel mounts → `connectedCallback` restores `collapsed` from localStorage
   (missing or invalid → expanded).
2. User clicks the chevron → `collapsed` flips → best-effort save to
   localStorage → Lit re-render: header stays, content shows or hides.
3. Page reload → step 1 restores the user's choice.

## Error Handling

- localStorage unavailable (private mode etc.): read fails silently →
  default expanded; write fails → `console.warn`, the toggle still works
  for the session.
- Corrupted stored value (not `'true'`/`'false'`) → treated as invalid →
  default expanded.
- Panel fetch states (loading, error, not-found, hint) are unaffected: each
  still renders below the permanent header, gated by the same `collapsed`
  flag.

## Testing Strategy

Mirror the source-viewer persistence tests:

- Expanded by default (no stored value): content visible.
- Click the chevron: content hidden, header and chevron still present.
- Persistence: collapse → new panel instance → starts collapsed.
- Invalid stored value (`'garbage'`) → starts expanded.
- The existing page tests (compat panel presence plus `.version` binding)
  must pass unchanged — the panel element stays mounted when collapsed.

## Open Questions

None blocking. Default state is expanded (decision made; a one-line flip if
product later wants collapsed-by-default). Showing a verdict-badge summary
in the collapsed header is explicitly out of scope (YAGNI).
