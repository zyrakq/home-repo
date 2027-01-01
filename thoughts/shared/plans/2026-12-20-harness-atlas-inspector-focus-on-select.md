# Atlas: Focus Inspector Panel on Canvas Component Click — Implementation Plan

**Goal:** When the side panel is already open, a canvas click that selects exactly one component switches the panel to Inspector; a closed panel is never auto-opened.

**Architecture:** One new guarded method `AtlasController.focusInspector()` (placed next to `setView()` / `togglePanel()`) plus one conditional call in `AtlasPage.onNodeSelected`. No new state, events, or persistence. `focusInspector()` never touches `panelOpen` (unlike `setView()`, which forces it to `true`).

**Design:** `thoughts/shared/designs/2026-12-20-harness-atlas-inspector-focus-on-select-design.md`

**Repo root for all paths:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui`

---

## Dependency Graph

```
Batch 1 (parallel): 1.1  [controller method + controller tests]
Batch 2 (parallel): 2.1  [page handler change — depends on 1.1]
```

Only two micro-tasks: this is a two-file feature. Task 2.1 calls `focusInspector()`, so it depends on Task 1.1.

---

## Batch 1: Controller (single implementer)

### Task 1.1: Add `focusInspector()` to `AtlasController` + unit tests
**File:** `src/pages/atlas.controller.ts`
**Test:** `src/pages/atlas.controller.test.ts` (append to existing file)
**Depends:** none

#### Implementation

Insert immediately after `togglePanel()` (currently ends at line 1403), keeping the panel-state methods grouped:

```typescript
  /** Switch an already-open panel to the Inspector view. Unlike
   * setView(), this never opens a closed panel: a canvas click must
   * not yank the panel open when the user deliberately hid it. */
  focusInspector(): void {
    if (this.panelOpen && this.activeView !== 'inspector') {
      this.activeView = 'inspector';
    }
    this.requestUpdate();
  }
```

Notes:
- `requestUpdate()` is called unconditionally, matching `setView()` / `togglePanel()` style (idempotent no-op re-render is fine and keeps the method simple).
- Do NOT use `setView('inspector')` — it sets `panelOpen = true` (line 1393), violating the no-auto-open constraint.
- Do NOT put the switch inside `select()` — the outliner path (`onOutlinerSelect`) also calls `select()` and must not trigger the switch.

#### Tests

Append after the `togglePanel flips the side panel and requests updates` test (ends at line 610), before the `// -- edge display modes --` comment (line 612). Uses existing helpers `makeHost()` (line 320) and `makeDeps()` (line 172); no `init()` needed since `focusInspector` doesn't touch snapshot state.

```typescript
  test('focusInspector switches an open panel to the inspector view', () => {
    const host = makeHost();
    const controller = new AtlasController(host, makeDeps());

    controller.setView('explorer'); // opens the panel on explorer
    expect(controller.panelOpen).toBe(true);
    expect(controller.activeView).toBe('explorer');

    controller.focusInspector();
    expect(controller.activeView).toBe('inspector');
    expect(controller.panelOpen).toBe(true);
    expect(host.updates).toBeGreaterThan(0);
  });

  test('focusInspector never opens a closed panel', () => {
    const controller = new AtlasController(makeHost(), makeDeps());

    expect(controller.panelOpen).toBe(false);

    controller.focusInspector();

    expect(controller.panelOpen).toBe(false);
    expect(controller.activeView).toBe('explorer');
  });

  test('focusInspector is a no-op when the inspector is already active', () => {
    const controller = new AtlasController(makeHost(), makeDeps());

    controller.setView('inspector');
    expect(controller.activeView).toBe('inspector');

    controller.focusInspector();

    expect(controller.activeView).toBe('inspector');
    expect(controller.panelOpen).toBe(true);
  });

  test('focusInspector works from the files view without opening the panel', () => {
    const controller = new AtlasController(makeHost(), makeDeps());

    controller.setView('files');
    controller.togglePanel(); // close the panel, keep files view
    expect(controller.panelOpen).toBe(false);

    controller.focusInspector();

    expect(controller.panelOpen).toBe(false);
    expect(controller.activeView).toBe('files');
  });
```

**Verify:**
```bash
cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui
bun test src/pages/atlas.controller.test.ts
```
**Commit:** `feat(atlas): add focusInspector panel switch to controller`

---

## Batch 2: Page handler (single implementer)

### Task 2.1: Call `focusInspector()` from `onNodeSelected`
**File:** `src/pages/atlas-page.ts`
**Test:** covered by Task 1.1 controller tests + typecheck (page-level DOM-event harness adds no value here; the handler is a two-line router)
**Depends:** 1.1

#### Implementation

Replace `onNodeSelected` (lines 557–563) with:

```typescript
  private readonly onNodeSelected = (
    event: CustomEvent<{ ids: string[]; additive: boolean }>
  ): void => {
    // Card click only selects; the source overlay is opened explicitly
    // from the inspector's "View source" action. When the click resolves
    // to exactly one component and the panel is already open, switch the
    // panel to the Inspector (focusInspector never opens a closed panel).
    this.controller.select(event.detail.ids, event.detail.additive);
    if (this.controller.selectedComponent !== null) {
      this.controller.focusInspector();
    }
  };
```

Notes:
- `selectedComponent` returns `null` (not `undefined`) when `selectedIds.length !== 1`, there is no snapshot, or the id is unknown — the check MUST be `!== null` (truthiness would also work for a component object, but `!== null` is the precise contract).
- `onOutlinerSelect` (lines 549–551) must NOT gain this call — outliner clicks happen inside the open panel and must not yank the view.
- Multi-select (shift-click / rubber-band) resolves to `selectedComponent === null` → no switch.
- The stale comment ("Card click only selects — the overlay is opened explicitly...") is replaced by the updated comment above.

**Verify:**
```bash
cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui
bun test src/pages/atlas.controller.test.ts   # full suite still green
bun run pre-build                              # bun i18n:build && tsc (typecheck)
bunx eslint src/pages/atlas-page.ts src/pages/atlas.controller.ts
```
Note: `tsconfig.json` excludes `src/**/*.test.ts` from typecheck, so `bun run pre-build` validates production code only; bun itself resolves the `@/` alias when running tests.

**Commit:** `feat(atlas): focus inspector panel on single-component canvas click`

---

## Final Verification

```bash
cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui
bun test                                        # whole UI suite
bun run pre-build                               # typecheck
```

## Manual Checklist (from design doc)

1. Panel open on Explorer → click a component card → panel switches to Inspector showing that component.
2. Panel closed → click a card → panel stays closed; selection still updates (activity bar / compare behavior unchanged).
3. Shift-click a second card (multi-select) → panel stays on its current view (Inspector renders nothing for multi-select).
4. Click a component in the outliner tree → panel stays on Explorer (no yank).
5. Panel open on Files → click a card → panel switches to Inspector.
