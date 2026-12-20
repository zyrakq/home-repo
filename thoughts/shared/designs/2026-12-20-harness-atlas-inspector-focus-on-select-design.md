---
date: 2026-12-20
topic: "Atlas: focus Inspector panel on canvas component click"
status: validated
---

## Problem Statement

In harness-atlas, clicking a component on the canvas only updates selection state (`selectedIds`). The side panel does not react: if the user has the Explorer or Files panel open and clicks a component to work with it, they must manually switch the panel to Inspector every time.

Desired behavior: when the side panel is open and a component is clicked on the canvas, the panel switches to Inspector automatically. When the panel is closed, nothing happens — the user may be short on screen space, and an auto-opening panel would be disruptive. Auto-open is explicitly out of scope.

## Constraints

- **No auto-open:** the rule must never set `panelOpen` to true. `AtlasController.setView()` forces `panelOpen = true` as a side effect, so it must NOT be used for this rule.
- **Controller owns panel state:** all panel-state mutations live in `AtlasController` (no global store, no event bus; the page is a thin router). The new logic must follow that pattern.
- **Canvas clicks only:** outliner clicks (`onOutlinerSelect` path) must not trigger the switch. The outliner renders inside the open panel; a user browsing the tree is deliberately using that view.
- **No persistence:** `activeView` / `panelOpen` are session-only; the rule must not introduce persistence.
- **Multi-selection must not switch:** shift-click and rubber-band selection produce multi-selections; the Inspector only renders a single component (`selectedComponent` is undefined otherwise), so a switch would land the user on an empty panel.

## Approach

Add a guarded, side-effect-free panel switch:

1. New `AtlasController` method `focusInspector()`: if `panelOpen` is true and `activeView` is not `'inspector'`, set `activeView = 'inspector'` and call `requestUpdate()`. It never touches `panelOpen`. Placed next to `setView()` / `togglePanel()`.
2. In `atlas-page.ts`, the existing `onNodeSelected` handler (bound to the canvas `node-selected` DOM event) calls `controller.select(...)` as today, then invokes `controller.focusInspector()` only when the selection resolves to exactly one component (the `selectedComponent` getter is defined).

Rejected alternatives:

- **`setView('inspector')` from the handler** — rejected: it forces `panelOpen = true`, violating the no-auto-open constraint.
- **Direct field mutation `controller.activeView = 'inspector'` from the page** — works (plain public field), but bypasses controller encapsulation; every other panel mutation is a controller method.
- **Switch inside `AtlasController.select()`** — rejected: `select()` is shared by the outliner path (`onOutlinerSelect` calls it with `reveal=true`), and outliner clicks must not yank the panel.
- **Switch on every `node-selected` regardless of selection size** — rejected: multi-select would switch to an Inspector that renders nothing.

## Architecture

No structural changes. One new method on `AtlasController` and one call site in `AtlasPage.onNodeSelected`. The existing `node-selected` DOM event remains the only canvas-to-page channel; no new events, no new state fields.

## Components

- **`AtlasController`** (`app/ui/src/pages/atlas.controller.ts`): owns `activeView`, `panelOpen`, `selectedIds`, `selectedComponent`. Gains `focusInspector()`.
- **`AtlasPage`** (`app/ui/src/pages/atlas-page.ts`): owns DOM event bindings. `onNodeSelected` gains the conditional `focusInspector()` call after `select()`.
- **`canvas-viewport`** (`app/ui/src/features/canvas/components/canvas-viewport.ts`): unchanged — already dispatches `node-selected` for card clicks and rubber-band selection.
- **`inspector-panel`, `outliner-panel`, `files-panel`**: unchanged; they already render from `activeView` / `panelOpen`.

## Data Flow

1. User clicks a component card → `canvas-viewport` pointer handler → internal `select()` → `node-selected` CustomEvent (bubbling, composed) with `{ ids, additive }`.
2. `AtlasPage.onNodeSelected` → `controller.select(ids, additive)` → `selectedIds` updated, compare pane picks reset, `requestUpdate()`.
3. Same handler checks `controller.selectedComponent`: defined (exactly one selected component) → `controller.focusInspector()`.
4. `focusInspector()`: `panelOpen && activeView !== 'inspector'` → `activeView = 'inspector'`, `requestUpdate()`.
5. Page re-render: panel branch renders `inspector-panel` with the selected component; activity-bar button states update (`aria-pressed` reflects `panelOpen && activeView`).
6. Panel closed → `focusInspector()` is a no-op; selection still updates as today.

## Error Handling

No new failure modes: the rule is a guarded state mutation. Unknown ids or empty selection resolve to `selectedComponent === undefined` → no switch. The method is idempotent (already on inspector → no-op).

## Testing Strategy

- **Controller unit tests** (if a UI test harness exists): `focusInspector()` — (a) panel open + explorer → switches to inspector, `panelOpen` unchanged; (b) panel closed → no state change; (c) already inspector → no-op; (d) never sets `panelOpen` to true.
- **Page-level:** `onNodeSelected` with a single id → `activeView` becomes inspector when panel open; multi-id or empty → unchanged.
- **Manual checklist:** panel open on Explorer → click card → Inspector appears; panel closed → click card → panel stays closed, selection works; shift-click second card → panel stays on Explorer; outliner click → panel stays on Explorer.

## Open Questions

- None blocking. Method naming (`focusInspector`) may be adjusted to codebase taste during planning.
