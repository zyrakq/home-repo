---
date: 2026-02-05
topic: "Version timeline horizontal arrows ribbon"
status: validated
---

# Version Timeline Horizontal Arrows Ribbon

## Problem Statement

In `harness-atlas`, the version chips at the bottom of the atlas page
(`version-timeline`) use `flex-wrap: wrap`. As versions accumulate, chips wrap
onto new lines; because the page grid row for the timeline is `auto`, the
timeline strip grows upward and progressively covers the canvas grid above.
There is no limit to how many versions can be imported, so this is unbounded.

## Constraints

- No visible scrollbar — the user explicitly wants arrow buttons, not a bar.
- Public API of `version-timeline` must not change (`versions`, `activeVersion`
  properties, `version-selected` event) so `atlas-page.ts` and tests keep
  working.
- Controller (`atlas.controller.ts`) and API layer are untouched — this is a
  presentation-only change.
- Must work with an arbitrarily large number of version chips.
- Follow existing conventions: Lit components, `ui-icon`, theme CSS variables.

## Approach

Convert the timeline into a **single-row ribbon with arrow controls**:

- Remove `flex-wrap: wrap`; the chip track becomes one row with horizontal
  scrolling.
- Chevron arrow buttons appear on both sides **only when the track overflows**.
- Arrows shift the ribbon smoothly at a deliberately slow speed.
- The active chip auto-scrolls into view when `activeVersion` changes.

Rejected alternatives:

- Styled native scrollbar — user explicitly requested arrows instead.
- Pagination (N chips per page) — breaks the continuous-ribbon feel.
- Auto-scrolling marquee — annoying; user must stay in control.

## Architecture

All changes live inside the `version-timeline` web component plus one new icon.

```
version-timeline (shadow DOM)
├── .wrap (flex row, full width)
│   ├── button.scroll-arrow.left   ← chevron-left, hidden when no overflow
│   ├── .track (flex, nowrap, overflow-x: auto, scrollbar hidden)
│   │   ├── ui-icon "clock"
│   │   └── button.chip × N (unchanged rendering)
│   └── button.scroll-arrow.right  ← chevron-right, hidden when no overflow
```

## Components

### `app/ui/src/features/versions/components/version-timeline.ts`

- **Track**: `display: flex; flex-wrap: nowrap; overflow-x: auto;` with
  `scrollbar-width: none` and `::-webkit-scrollbar { display: none }`. Native
  scroll capability is kept (trackpad/wheel still work) but the scrollbar is
  invisible — arrows are the primary affordance.
- **Overflow detection**: computed after each render and on
  `versions`/`activeVersion` updates via `ResizeObserver` on the track plus a
  scroll listener. Arrows render only when `scrollWidth > clientWidth`. Each
  arrow is `disabled` at its scroll edge (scrollLeft ≈ 0 / ≈ max).
- **Arrow behaviour**:
  - Click: smooth scroll by ~80% of the visible track width
    (`scrollBy({ behavior: 'smooth' })`).
  - Press-and-hold: continuous slow drift via `requestAnimationFrame`
    (~60 px/s). Release (pointerup / pointerleave / pointercancel) stops it.
  - ARIA: `aria-label` "Scroll versions left/right" (localized via `msg`).
- **Active chip visibility**: on `activeVersion` change (including programmatic
  changes driven by the controller), scroll the active chip into view with
  `scrollIntoView({ block: 'nearest', inline: 'nearest' })`.
- **Reset on version list change**: when `versions` changes (project switch),
  scroll position resets to the active chip.

### `app/ui/src/shared/components/ui-icon.ts`

- Add a `chevron-left` icon (mirror of the existing `chevron-right` polyline)
  and register it in the icon-name list. Currently only `chevron-right`,
  `chevron-down`, `chevron-up` exist.

### `app/ui/src/pages/atlas-page.ts`

- **No changes.** The `auto` grid row now stays at single-line height because
  the ribbon never wraps, so the canvas above is never covered.

## Data Flow

Unchanged. Chip click → `version-selected` CustomEvent →
`onVersionSelected` in `atlas-page.ts` → `controller.setVersion(label)`.
Arrows are purely presentational mechanics inside the component's shadow DOM;
no controller, API, or event contract changes.

## Error Handling

- 0 versions: existing "No versions imported yet." message renders, no arrows.
- 1 chip / content fits: overflow detection hides both arrows entirely.
- Window resize / font-size change: `ResizeObserver` re-evaluates overflow and
  shows/hides arrows live.
- Rapid version switching: scroll-into-view uses the latest `activeVersion`
  only; no queued animations to clean up.
- Component detach: `disconnectedCallback` cancels any running
  `requestAnimationFrame` loop and disconnects the observer.

## Testing Strategy

Extend component tests (new `version-timeline` test or alongside existing
`atlas-page.test.ts` conventions):

1. Few versions that fit → arrows are not rendered.
2. Overflow (stub `scrollWidth`/`clientWidth`) → both arrows render.
3. Arrow at scroll edge → disabled state.
4. Click right arrow → track scrollLeft advances by ~80% of client width.
5. Press-and-hold → continuous scroll; release stops it.
6. `activeVersion` change → active chip scrolled into view.
7. Existing `atlas-page` tests must pass unchanged (public API untouched).

## Open Questions

None.
