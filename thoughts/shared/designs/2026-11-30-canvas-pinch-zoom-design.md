---
date: 2026-11-30
topic: "Pinch-to-zoom for the plugin grid (mobile)"
status: validated
---

# Pinch-to-zoom for the plugin grid (mobile)

## Problem Statement

On mobile layouts, the plugin grid in harness-atlas (`collection/project-stack-collection/stacks/tools/harness-atlas`) cannot be zoomed with a two-finger pinch gesture. A pinch currently produces two independent pointer streams that the single-slot drag state machine cannot interpret — the second pointerdown overwrites the first gesture, so the grid janks instead of zooming.

Zoom today is wheel-only: `onWheel` in `canvas-viewport.ts` calls `zoomAroundPoint(...)` with pointer-anchored zoom. There is no touch/gesture handling anywhere in the UI.

## Constraints

- Stack: Lit 3 web components, DOM + CSS transforms (no canvas library). Keep it that way.
- Reuse existing, unit-tested math: `zoomAroundPoint`, `clampZoom` (MIN_ZOOM 0.2, MAX_ZOOM 3) in `app/ui/src/features/canvas/services/grid.ts`. No new zoom math.
- `touch-action: none` is already set on `.viewport` — the browser will not fight the gesture. Do not change it.
- No new dependencies (no gesture libraries).
- Coordinate conversion must keep using `viewportPoint(event)` (getBoundingClientRect of `.viewport`); `event.offsetX/offsetY` is forbidden per the file's header comment.
- Do not break existing mouse interactions: pan drag, node drag, rubber-band, block drag/resize.

## Approach

Extend the existing Pointer Events drag state machine with a two-pointer `'pinch'` gesture kind. The transform model (`{ pan, zoom }`) is unchanged; pinch only supplies a midpoint anchor and a scale ratio to the existing `zoomAroundPoint` math.

Rejected alternatives:
- Gesture library (hammer.js etc.) — extra dependency for one gesture.
- Separate `touchstart/touchmove` layer — duplicates logic; Pointer Events cover everything.

## Architecture

`canvas-viewport.ts` (the only component that changes):

1. **DragState extension**: add kind `'pinch'` carrying:
   - the two active `pointerId`s
   - start midpoint (viewport coords), start distance between pointers
   - start `Transform` (pan + zoom snapshot)
2. **Gesture promotion** (`onPointerDown`):
   - If a `'pan'` drag is active (or no drag, background tap) and a second pointer goes down → cancel/replace current drag with `'pinch'`, capture the second pointer on `.viewport`.
   - If the active drag is `'node' | 'rubber' | 'block' | 'resize' | 'block-resize'` → ignore the second pointer; a stray second finger must not abort card/block manipulation.
3. **Pinch update** (`onPointerMove`):
   - Track only pointers matching the stored `pointerId`s (filter by `pointerId` in move/up handlers — currently missing).
   - Compute current midpoint and distance. Then:
     - `zoom = clampZoom(startZoom × (distance / startDistance))`
     - `pan = midpoint − ((startMidpoint − startPan) / startZoom) × zoom`
   - This yields simultaneous pinch-zoom and two-finger pan (map-like behaviour), anchored so the surface point under the finger midpoint stays put.
4. **Gesture end** (`onPointerUp` / `pointercancel`):
   - One finger lifts → pinch ends. If the other pointer is still down, seamlessly start a fresh `'pan'` drag from the remaining pointer (re-anchored at its current position) so the gesture doesn't "jump".
   - Both lift → clear drag state.
5. **Rendering**: no changes. `transform` change already re-renders surface transform, screen-space grid background (`gridBackground`), and zoom-hint readout.

## Components

- `app/ui/src/features/canvas/components/canvas-viewport.ts` — DragState extension, gesture promotion/demotion, pointerId filtering, second-pointer capture.
- `app/ui/src/features/canvas/services/grid.ts` — expected unchanged; reuse `zoomAroundPoint`/`clampZoom` if the pan formula maps onto them cleanly.
- `app/ui/src/features/canvas/components/canvas-viewport.test.ts` — new tests.

## Data Flow

Two pointers down on `.viewport` → pointerdown #2 promotes drag to `'pinch'` (snapshot midpoint/distance/transform) → each pointermove recomputes midpoint + distance ratio → new clamped `Transform` assigned to `this.transform` → Lit re-render applies `translate(...) scale(zoom)` on `.surface`, updates grid background and zoom-hint → finger lift demotes to `'pan'` or clears drag.

## Error Handling

- `pointercancel` (e.g. incoming call, browser gesture steal) → treat as pointer-up for that pointer; end pinch, clear overrides.
- Distance collapse (fingers cross, distance ≈ 0) → clamp zoom handles the value; guard division by keeping the start distance snapshot (never divide by current distance).
- Second pointer arriving on a card/block during an active manipulation drag → ignored (no state corruption).
- Missing pointerup (edge cases) → `pointercancel` + existing drag-clearing paths cover; filter by pointerId prevents phantom moves from unrelated pointers.

## Testing Strategy

Unit tests (bun test, colocated) in `canvas-viewport.test.ts`:
- Pan drag + second pointerdown → drag becomes `'pinch'` with correct snapshot.
- Pinch move: midpoint pan + zoom ratio applied; zoom clamped to [0.2, 3].
- Anchor invariance: surface point under the start midpoint stays under the moving midpoint.
- One finger up during pinch → remaining pointer continues as `'pan'` without jump.
- Second pointerdown during node/block/resize drag → ignored (drag kind unchanged).
- Move/up events from a third/untracked pointerId → ignored.
- Existing grid math tests (`grid.test.ts`) keep passing unchanged.

Manual verification: mobile viewport (devtools touch emulation + real device) — pinch zoom in/out, two-finger pan, one-finger pan, node drag with a stray second finger.

## Open Questions

None.
