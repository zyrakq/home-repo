# Canvas Pinch-to-Zoom Implementation Plan

**Goal:** Add two-finger pinch-to-zoom (with simultaneous two-finger pan) to the plugin grid viewport in harness-atlas, without breaking any existing mouse/touch interaction.

**Architecture:** Extend the existing Pointer Events drag state machine in `canvas-viewport.ts` with a `'pinch'` drag kind. The pinch math maps cleanly onto the existing, unit-tested `zoomAroundPoint`/`clampZoom` (anchor the clamped zoom at the gesture-start midpoint, then add the midpoint delta as the two-finger pan) — `grid.ts` stays untouched. The pinch math and the promotion gate are extracted as exported pure functions (same pattern as the existing `hitsDragGuard`) so they are unit-testable without mounting the component.

**Design:** `thoughts/shared/designs/2026-11-30-canvas-pinch-zoom-design.md`

**Target repo:** `collection/project-stack-collection/stacks/tools/harness-atlas` — all paths below are relative to `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/`.

---

## Implementation decisions (gap-filling)

1. **Pinch math via `zoomAroundPoint`, not a new formula.** The design formula
   `pan = midpoint − ((startMidpoint − startPan) / startZoom) × zoom` is exactly
   `zoomAroundPoint({pan: startPan, zoom: startZoom}, startMidpoint, startZoom × ratio)`
   plus the translation `(midpoint − startMidpoint)`. So the pure helper
   `pinchTransform()` calls `zoomAroundPoint` (which clamps via `clampZoom`) and adds
   the two-finger pan delta. No new zoom math, `grid.ts` unchanged.
2. **Pure exports for testability.** The file's established test convention
   (`canvas-viewport.test.ts` header) is: the drag state machine is NOT mounted in
   tests; pure logic is extracted and exported. Following that:
   - `pinchTransform(start, startMidpoint, startDistance, midpoint, distance)` — the math.
   - `pinchPromotable(kind)` — the promotion gate (`null | 'pan'` → true).
   - `DragKind` — the exported kind union type.
   The state-machine wiring itself (promotion, demotion, pointerId filtering) is
   verified by the existing suite + typecheck + the manual checklist.
3. **Pointer tracking.** `DragState` gains `pointerId` (single-pointer drags) and
   `lastScreen` (the pointer's latest viewport point, needed to snapshot the first
   finger's CURRENT position at pinch promotion — its `startScreen` is stale once it
   has panned). Pinch state carries both pointer ids, their last positions, and the
   gesture-start snapshot.
4. **Promotion placement.** The second-pointerdown check sits at the top of
   `onPointerDown`, right after the `hitsDragGuard` guard (a second finger on a
   hide/chain button never steals the gesture). It runs BEFORE card/head/handle
   detection so a second finger landing on a card during a pan promotes to pinch
   (map-like) instead of starting a node drag.
5. **Demotion.** One finger lifting re-anchors a fresh `'pan'` drag at the remaining
   pointer's last recorded position with the current pan — zero jump. `pointercancel`
   already routes to `onPointerUp`, so it is treated as a lift for free.
6. **Distance-collapse guard.** The math only ever divides by the START distance
   snapshot; if that is 0 (fingers landed on the same spot) the ratio falls back to 1
   (pure two-finger pan). `clampZoom` handles any current-distance collapse.

---

## Dependency Graph

```
Batch 1 (parallel): 1.1 [pure pinch math + promotion gate + tests]
Batch 2 (parallel): 2.1 [DragState extension + pointerId stamping/filtering]
Batch 3 (parallel): 2.2 [pinch promotion/demotion wiring + manual checklist]
```

(2.1 and 2.2 both edit `canvas-viewport.ts`, so they are strictly sequential —
each is one reviewable commit.)

---

## Batch 1: Pure pinch math (1 implementer)

### Task 1.1: Pinch transform math + promotion gate (+ tests)
**File:** `src/features/canvas/components/canvas-viewport.ts`
**Test:** `src/features/canvas/components/canvas-viewport.test.ts`
**Depends:** none

**Step A — test first.** In `src/features/canvas/components/canvas-viewport.test.ts`,
replace the dynamic import line and append the new suites. The file becomes:

```typescript
// features/canvas/components/canvas-viewport.test.ts
//
// bun tests for the viewport's pure drag-guard predicate and the pure
// pinch math: pointerdowns on the interactive controls inside cards and
// block heads (hide, chain) must never start a drag, and a two-finger
// pinch must zoom around the start midpoint while following the moving
// midpoint. The full drag state machine is not mounted here — pure
// logic is extracted as exported functions.

import { installDom } from '@/testing/dom';
import { describe, expect, test } from 'bun:test';
import { MAX_ZOOM, MIN_ZOOM, screenToSurface, type Transform } from '../services/grid';

// Register the DOM globals before lit and the component are imported.
installDom();

const { hitsDragGuard, pinchPromotable, pinchTransform } = await import(
  './canvas-viewport'
);

function el(...classes: string[]): Element {
  const element = document.createElement('div');
  element.classList.add(...classes);
  return element;
}

describe('hitsDragGuard', () => {
  test('a path through .node-hide is guarded', () => {
    expect(hitsDragGuard([el('card'), el('node-hide')])).toBe(true);
  });

  test('a path through .block-hide is guarded', () => {
    expect(hitsDragGuard([el('block-head'), el('block-hide')])).toBe(true);
  });

  test('a path through .block-chain is guarded', () => {
    expect(
      hitsDragGuard([el('block-head'), el('block-chain', 'chained')])
    ).toBe(true);
  });

  test('a plain card or block-head path is not guarded', () => {
    expect(hitsDragGuard([el('block-head'), el('block-title')])).toBe(false);
    expect(hitsDragGuard([el('card'), el('card-name')])).toBe(false);
  });

  test('non-element path entries are ignored', () => {
    expect(hitsDragGuard([null, el('block-hide')])).toBe(true);
    expect(hitsDragGuard([null])).toBe(false);
  });
});

describe('pinchTransform', () => {
  const start: Transform = { pan: { x: 100, y: 50 }, zoom: 1 };
  const startMidpoint = { x: 200, y: 100 };
  const startDistance = 100;

  test('zooms around the start midpoint when the fingers only spread', () => {
    const result = pinchTransform(
      start,
      startMidpoint,
      startDistance,
      startMidpoint,
      200
    );
    expect(result.zoom).toBe(2);
    expect(screenToSurface(startMidpoint, result)).toEqual(
      screenToSurface(startMidpoint, start)
    );
  });

  test('keeps the surface point under the start midpoint under the moving midpoint', () => {
    const midpoint = { x: 260, y: 160 };
    const result = pinchTransform(
      start,
      startMidpoint,
      startDistance,
      midpoint,
      200
    );
    expect(result.zoom).toBe(2);
    expect(screenToSurface(midpoint, result)).toEqual(
      screenToSurface(startMidpoint, start)
    );
  });

  test('a ratio of 1 is a pure two-finger pan by the midpoint delta', () => {
    const midpoint = { x: 230, y: 130 };
    const result = pinchTransform(
      start,
      startMidpoint,
      startDistance,
      midpoint,
      startDistance
    );
    expect(result.zoom).toBe(1);
    expect(result.pan).toEqual({ x: 130, y: 80 });
  });

  test('clamps the zoom into [MIN_ZOOM, MAX_ZOOM]', () => {
    const zoomedIn = pinchTransform(
      start,
      startMidpoint,
      startDistance,
      startMidpoint,
      startDistance * 10
    );
    expect(zoomedIn.zoom).toBe(MAX_ZOOM);
    const zoomedOut = pinchTransform(
      start,
      startMidpoint,
      startDistance,
      startMidpoint,
      startDistance * 0.001
    );
    expect(zoomedOut.zoom).toBe(MIN_ZOOM);
  });

  test('a collapsed start distance falls back to a pure pan (no NaN)', () => {
    const midpoint = { x: 220, y: 120 };
    const result = pinchTransform(start, startMidpoint, 0, midpoint, 50);
    expect(Number.isNaN(result.pan.x)).toBe(false);
    expect(result.zoom).toBe(1);
    expect(result.pan).toEqual({ x: 120, y: 70 });
  });
});

describe('pinchPromotable', () => {
  test('an idle viewport or an active background pan promotes to pinch', () => {
    expect(pinchPromotable(null)).toBe(true);
    expect(pinchPromotable('pan')).toBe(true);
  });

  test('manipulation drags and an active pinch never promote', () => {
    for (const kind of [
      'node',
      'rubber',
      'block',
      'resize',
      'block-resize',
      'pinch',
    ] as const) {
      expect(pinchPromotable(kind)).toBe(false);
    }
  });
});
```

**Verify the tests FAIL** (pinch exports don't exist yet):
`bun test src/features/canvas/components/canvas-viewport.test.ts`

**Step B — implementation.** In `src/features/canvas/components/canvas-viewport.ts`,
insert directly AFTER the `hitsDragGuard` function (before `interface DragState`):

```typescript
/** Every gesture the drag state machine can be in. */
export type DragKind =
  | 'pan'
  | 'node'
  | 'rubber'
  | 'block'
  | 'resize'
  | 'block-resize'
  | 'pinch';

/**
 * Transform produced by a two-finger pinch gesture.
 *
 * `start` is the transform snapshot at gesture start; `startMidpoint` /
 * `startDistance` are the finger midpoint and spread at that moment;
 * `midpoint` / `distance` are the current ones. The surface point under
 * the START midpoint stays under the CURRENT midpoint (map-like
 * behaviour: simultaneous pinch-zoom and two-finger pan). The zoom is
 * `start.zoom × (distance / startDistance)`, clamped through
 * zoomAroundPoint/clampZoom.
 *
 * Exported pure for unit testing (the drag state machine itself is not
 * mounted in tests).
 */
export function pinchTransform(
  start: Transform,
  startMidpoint: Point,
  startDistance: number,
  midpoint: Point,
  distance: number
): Transform {
  // Fingers can collapse onto the same spot: never divide by ~0 — a
  // zero start distance falls back to ratio 1 (pure two-finger pan).
  const ratio = startDistance > 0 ? distance / startDistance : 1;
  // zoomAroundPoint anchors the clamped zoom around the START midpoint;
  // the midpoint delta then adds the two-finger pan on top.
  const anchored = zoomAroundPoint(start, startMidpoint, start.zoom * ratio);
  return {
    zoom: anchored.zoom,
    pan: {
      x: anchored.pan.x + (midpoint.x - startMidpoint.x),
      y: anchored.pan.y + (midpoint.y - startMidpoint.y),
    },
  };
}

/**
 * True when a second pointerdown may promote the active gesture to a
 * pinch: only an idle viewport or a background pan is interruptible.
 * Node/block/resize/rubber manipulations and an active pinch ignore
 * stray pointers.
 *
 * Exported pure for unit testing.
 */
export function pinchPromotable(kind: DragKind | null): boolean {
  return kind === null || kind === 'pan';
}
```

(`zoomAroundPoint`, `Point`, `Transform` are already imported at the top of the file — no import changes needed.)

**Verify:** `bun test src/features/canvas/components/canvas-viewport.test.ts` — all green.
**Commit:** `feat(canvas): add pure pinch transform math and promotion gate`

---

## Batch 2: DragState extension + pointer filtering (1 implementer)

### Task 2.1: Track pointer ids on every drag; filter move/up by pointerId
**File:** `src/features/canvas/components/canvas-viewport.ts`
**Test:** existing `src/features/canvas/components/canvas-viewport.test.ts` (must stay green)
**Depends:** 1.1 (uses the `DragKind` type)

**Step A — replace `interface DragState`** (lines ~88–101) with:

```typescript
interface DragState {
  kind: DragKind;
  startScreen: Point;
  startPan: Point;
  /** The captured pointer for single-pointer drags: moves/ups from any
   * other pointer id are ignored (a stray second finger must not
   * corrupt an in-flight gesture). */
  pointerId?: number;
  /** The pointer's latest viewport point, refreshed on every move. A
   * pinch promotion needs the first finger's CURRENT position — its
   * `startScreen` anchor goes stale as soon as it has panned. */
  lastScreen?: Point;
  /** Pinch: the two tracked pointers and their latest viewport points
   * (seeded at promotion, updated on every pinch move; the demotion to
   * a one-finger pan re-anchors from these). */
  pinchPointers?: { ids: [number, number]; last: Record<number, Point> };
  /** Pinch: gesture-start snapshot feeding pinchTransform(). */
  pinchStart?: { midpoint: Point; distance: number; zoom: number };
  nodeId?: string;
  nodeStart?: Point;
  /** Block drag: the grabbed frame — its `id` is the blockId and its
   * `x`/`y` the frame origin at pointerdown (overrides included). */
  blockFrame?: BlockFrame;
  /** Block drag: memberId → surface position at pointerdown. */
  memberStarts?: Record<string, Point>;
  /** Resize drags: the size at pointerdown. */
  startSize?: SizeOverride;
}
```

**Step B — stamp `pointerId` at all SIX drag-creation sites in `onPointerDown`.**
Each existing `this.drag = { kind: ..., startScreen: point, startPan: ... }`
gains one line `pointerId: event.pointerId,` right after `startPan`. Concretely:

```typescript
        this.drag = {
          kind: 'resize',
          startScreen: point,
          startPan: { ...this.transform.pan },
          pointerId: event.pointerId,
          nodeId: id,
          startSize: this.effectiveSizes[id] ?? {
            width: NODE_WIDTH,
            height: NODE_HEIGHT,
          },
        };
```

```typescript
      this.drag = {
        kind: 'node',
        startScreen: point,
        startPan: { ...this.transform.pan },
        pointerId: event.pointerId,
        nodeId: id,
        nodeStart: start,
      };
```

```typescript
        this.drag = {
          kind: 'block',
          startScreen: point,
          startPan: { ...this.transform.pan },
          pointerId: event.pointerId,
          blockFrame: frame,
          memberStarts,
        };
```

```typescript
        this.drag = {
          kind: 'block-resize',
          startScreen: point,
          startPan: { ...this.transform.pan },
          pointerId: event.pointerId,
          blockFrame: frame,
          startSize: { width: frame.width, height: frame.height },
        };
```

```typescript
      this.drag = {
        kind: 'rubber',
        startScreen: point,
        startPan: { ...this.transform.pan },
        pointerId: event.pointerId,
      };
```

```typescript
      this.drag = {
        kind: 'pan',
        startScreen: point,
        startPan: { ...this.transform.pan },
        pointerId: event.pointerId,
      };
```

**Step C — filter `onPointerMove`.** Replace its opening with:

```typescript
  private onPointerMove(event: PointerEvent) {
    if (!this.drag) return;
    // Single-pointer drags follow only their captured pointer: moves
    // from any other pointer id (a stray second finger) are ignored.
    if (
      this.drag.pointerId !== undefined &&
      event.pointerId !== this.drag.pointerId
    ) {
      return;
    }
    const point = this.viewportPoint(event);
    this.drag.lastScreen = point;
    const dx = point.x - this.drag.startScreen.x;
    const dy = point.y - this.drag.startScreen.y;
```

(the rest of the existing move body is unchanged)

**Step D — filter `onPointerUp`.** Replace its opening with:

```typescript
  private onPointerUp(event: PointerEvent) {
    if (!this.drag) return;
    // Only the captured pointer may end its drag: a pointercancel/up
    // from an unrelated pointer must not clear an in-flight gesture.
    if (
      this.drag.pointerId !== undefined &&
      event.pointerId !== this.drag.pointerId
    ) {
      return;
    }
    const drag = this.drag;
    this.drag = null;
```

(the rest of the existing up body is unchanged)

**Verify:**
- `bun test src/features/canvas/components/canvas-viewport.test.ts` — green.
- `bunx tsc` — no errors.
**Commit:** `feat(canvas): track and filter pointer ids per drag gesture`

---

## Batch 3: Pinch promotion / demotion wiring (1 implementer)

### Task 2.2: Two-pointer pinch gesture in the state machine
**File:** `src/features/canvas/components/canvas-viewport.ts`
**Test:** existing suite (pure math already covered by Task 1.1; the mounted state machine is verified per the file's convention by typecheck + the manual checklist below)
**Depends:** 2.1

**Step A — promotion in `onPointerDown`.** Immediately AFTER the
`if (hitsDragGuard(path)) { return; }` block and BEFORE the
`if (card && card.dataset['nodeId'])` branch, insert:

```typescript
    // A second pointer while a gesture is already running: promote an
    // idle/background pan to a two-finger pinch. A manipulation drag
    // (node/block/resize/rubber) or an active pinch ignores the stray
    // pointer — a second finger must never abort card/block work.
    if (this.drag) {
      if (pinchPromotable(this.drag.kind)) {
        this.promoteToPinch(event);
      }
      return;
    }
```

**Step B — add the three pinch handlers** after `onPointerDown` (before
`onPointerMove`):

```typescript
  /**
   * Promote the active single-pointer pan to a two-finger pinch:
   * snapshot both pointers' viewport points, their midpoint/distance
   * and the current transform, and capture the second pointer on the
   * viewport so its moves keep arriving during the gesture.
   */
  private promoteToPinch(second: PointerEvent) {
    const first = this.drag!;
    const firstId = first.pointerId;
    if (firstId === undefined) return;
    const p1 = first.lastScreen ?? first.startScreen;
    const p2 = this.viewportPoint(second);
    (second.currentTarget as HTMLElement).setPointerCapture(second.pointerId);
    second.preventDefault();
    this.drag = {
      kind: 'pinch',
      startScreen: p2,
      startPan: { ...this.transform.pan },
      pinchPointers: {
        ids: [firstId, second.pointerId],
        last: { [firstId]: p1, [second.pointerId]: p2 },
      },
      pinchStart: {
        midpoint: { x: (p1.x + p2.x) / 2, y: (p1.y + p2.y) / 2 },
        distance: Math.hypot(p2.x - p1.x, p2.y - p1.y),
        zoom: this.transform.zoom,
      },
    };
  }

  /**
   * Pinch move: refresh the moved pointer's position, then recompute
   * midpoint + distance and apply pinchTransform (clamped zoom around
   * the start midpoint + two-finger pan). Moves from a third, untracked
   * pointer id are ignored.
   */
  private onPinchMove(event: PointerEvent) {
    const drag = this.drag!;
    const { ids, last } = drag.pinchPointers!;
    if (!ids.includes(event.pointerId)) return;
    const point = this.viewportPoint(event);
    last[event.pointerId] = point;
    const a = last[ids[0]];
    const b = last[ids[1]];
    if (!a || !b) return;
    this.transform = pinchTransform(
      { pan: drag.startPan, zoom: drag.pinchStart!.zoom },
      drag.pinchStart!.midpoint,
      drag.pinchStart!.distance,
      { x: (a.x + b.x) / 2, y: (a.y + b.y) / 2 },
      Math.hypot(b.x - a.x, b.y - a.y)
    );
  }

  /**
   * Pinch end: one finger lifting demotes the gesture to a fresh pan
   * anchored at the remaining pointer's latest position with the
   * current pan (no jump); the last finger lifting clears the drag.
   * pointercancel is wired to onPointerUp and treated as a lift.
   */
  private onPinchUp(event: PointerEvent) {
    const drag = this.drag!;
    const { ids, last } = drag.pinchPointers!;
    if (!ids.includes(event.pointerId)) return;
    const remainingId = ids[0] === event.pointerId ? ids[1] : ids[0];
    const remaining = last[remainingId];
    if (remaining) {
      this.drag = {
        kind: 'pan',
        startScreen: remaining,
        startPan: { ...this.transform.pan },
        pointerId: remainingId,
        lastScreen: remaining,
      };
    } else {
      this.drag = null;
    }
    event.preventDefault();
  }
```

**Step C — route pinch through the existing handlers.** At the top of
`onPointerMove` (after `if (!this.drag) return;`, BEFORE the pointerId filter
added in Task 2.1) insert:

```typescript
    if (this.drag.kind === 'pinch') {
      this.onPinchMove(event);
      return;
    }
```

At the top of `onPointerUp` (after `if (!this.drag) return;`, BEFORE the
pointerId filter) insert:

```typescript
    if (this.drag.kind === 'pinch') {
      this.onPinchUp(event);
      return;
    }
```

No template/render changes: `this.transform` assignment already re-renders the
surface transform, the screen-space grid background and the zoom-hint readout.
`touch-action: none` on `.viewport` is already set — do not touch it.

**Step D — update the file-header Pointer model comment.** After the line
`// - the wheel zooms around the pointer, clamped.` add:

```
// - two fingers down pinch-zoom around the finger midpoint while
//   two-finger panning (map-like); one finger lifting continues as a
//   one-finger pan from the remaining pointer;
```

**Verify:**
- `bun test` (full suite, incl. `grid.test.ts` which must pass unchanged) — green.
- `bunx tsc` — no errors.
- Manual checklist (devtools touch emulation, then a real device):
  1. Two-finger pinch in/out — zoom clamped at 20% / 300%, grid background and zoom-hint update.
  2. Two-finger twist-free drag — the surface pans with the fingers (no zoom change).
  3. Pinch, lift one finger, keep dragging — continues as a one-finger pan with no jump.
  4. One-finger background pan still works; wheel zoom still works.
  5. Node drag with a stray second finger landing anywhere — the node drag is unaffected.
  6. Block drag and node/block resize with a stray second finger — unaffected.
  7. Rubber-band (shift-drag) with a stray second finger — unaffected.
  8. Pinch starting with one finger on a card — promotes to pinch (map-like), no accidental node move.
  9. `pointercancel` mid-pinch (emulate via devtools) — gesture ends cleanly, no stuck drag.

**Commit:** `feat(canvas): two-finger pinch-zoom and pan on the viewport`

---

## Verification summary

From `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/`:

```sh
bun test src/features/canvas/components/canvas-viewport.test.ts   # Task 1.1, after each task
bun test                                                          # full suite (grid.test.ts unchanged)
bunx tsc                                                          # typecheck (same as pre-build)
```

No new dependencies; `grid.ts` untouched; existing mouse interactions covered by the manual checklist.
