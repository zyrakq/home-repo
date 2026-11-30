# Version Timeline Horizontal Arrows Ribbon Implementation Plan

**Goal:** Turn the `version-timeline` chip strip into a single-row, non-wrapping ribbon with hidden scrollbar and chevron arrow buttons (click = smooth step, press-and-hold = slow drift) that appear only on overflow, plus a new `chevron-left` icon — without touching the public component API or `atlas-page.ts`.

**Architecture:** All changes live inside the `version-timeline` Lit web component (shadow DOM: `.wrap` flex row → optional arrow buttons flanking a `.track` that is `flex nowrap overflow-x: auto` with the scrollbar hidden) plus one new entry in the `ui-icon` registry. Overflow state is computed from `scrollWidth`/`clientWidth` after each render, on scroll, and via a `ResizeObserver`; the active chip auto-scrolls into view on `versions`/`activeVersion` changes. Controller, API layer, and `atlas-page.ts` are untouched.

**Design:** `thoughts/shared/designs/2026-02-05-version-timeline-arrows-design.md`

**Target project root (all paths below are relative to it):**
`collection/project-stack-collection/stacks/tools/harness-atlas`

---

## Research findings (environment facts the implementer can rely on)

- **No `.mindmodel/` directory exists** in this repo — conventions were taken from the existing code instead.
- **Test conventions** (model: `app/ui/src/shared/components/colour-picker.test.ts`, `app/ui/src/pages/atlas-page.test.ts`): `bun:test` + `installDom()` from `@/testing/dom` (shared happy-dom `GlobalWindow`, memoized — must be called BEFORE importing Lit/component modules, so components are imported dynamically with `await import(...)`), then `new Component()`, set props, `document.body.appendChild`, `await el.updateComplete`, query `el.shadowRoot!`. Run with `bun test` from `app/ui`.
- **happy-dom 21.0.4 facts** (verified in `node_modules/happy-dom/lib`):
  - `ResizeObserver` exists but `observe()`/`disconnect()` are no-ops — the callback never fires. Tests re-evaluate overflow by dispatching a `scroll` event on the track (the component listens for it).
  - `Element.scrollBy({ left, behavior })` synchronously updates `scrollLeft` (no animation) — the click test can assert `scrollLeft` directly.
  - `Element.scrollIntoView()` is a **no-op** — the active-chip test installs a spy on the chip element and asserts the call + options.
  - `PointerEvent` is exported and constructible; `requestAnimationFrame`/`cancelAnimationFrame` exist on the window but are timer-loop driven — the hold/drift test installs a manual rAF pump on `globalThis` (and restores it) for determinism.
  - There is no layout engine: `scrollWidth`/`clientWidth` are always 0. Tests stub them with `Object.defineProperty(track, 'scrollWidth', { value, configurable: true })`.
- **`atlas-page.test.ts` never references `version-timeline` directly** (grep confirms) — keeping the public API (`versions`, `activeVersion`, `version-selected`) unchanged keeps it green with zero edits.
- **`atlas-page.ts` usage (lines 305–309)** passes `.versions`, `.activeVersion`, `@version-selected` — exactly the API we preserve.
- **Localization:** `lit-localize` with `sourceLocale: en`, `ru.xlf` in `app/ui/xliff/`; `bun run i18n:extract` regenerates it preserving existing translations; untranslated strings fall back to English at runtime, so the component task builds green on its own.
- **`ui-icon.ts`**: `ICON_NAMES` const array + `ICONS: Record<IconName, string>` map of feather-style 24×24 SVG innards; `chevron-right` is `'<polyline points="9 18 15 12 9 6"/>'`. The mirrored left chevron is `'<polyline points="15 18 9 12 15 6"/>'` (x → 24−x).
- **Design gaps filled by this plan** (decisions, not design silence):
  - *Click vs hold disambiguation:* drift starts only after the pointer rests 250 ms (`HOLD_DELAY`); a quick click never drifts, so it always smooth-scrolls. A hold that actually moved the track sets a `_drifted` flag which suppresses the trailing `click` (otherwise release would double-scroll).
  - *Drift edge safety:* the drift loop self-stops when the track reaches its scroll edge (a disabled arrow no longer receives `pointerup`, so the loop must stop itself).
  - *Release triggers:* `pointerup` / `pointerleave` / `pointercancel` on the button (covers releasing outside the button), plus `disconnectedCallback` cleanup.
  - *Drift timing:* per-frame delta from the rAF timestamp (clamped to 100 ms), speed 60 px/s, first frame is a no-op (dt = 0) so the loop is deterministic under a manual pump.

---

## Dependency Graph

```
Batch 1 (parallel): 1.1                          [ui-icon chevron-left — no deps]
Batch 2 (parallel): 2.1                          [version-timeline rewrite — deps: 1.1 (template uses name="chevron-left", typed IconName)]
Batch 3 (parallel): 3.1                          [i18n extract + ru targets — deps: 2.1 (msg strings must exist)]
Batch 4:            4.1                          [final verification — deps: all]
```

---

## Batch 1: Icon registry (1 implementer)

### Task 1.1: Add `chevron-left` icon to the registry
**File:** `app/ui/src/shared/components/ui-icon.ts`
**Test:** `app/ui/src/shared/components/ui-icon.test.ts` (new)
**Depends:** none

**Edit 1 — `ICON_NAMES`** (line ~31). Before:

```typescript
  'chevron-right',
  'chevron-down',
```

After:

```typescript
  'chevron-right',
  'chevron-left',
  'chevron-down',
```

**Edit 2 — `ICONS` map** (line ~90). Before:

```typescript
  'chevron-right': '<polyline points="9 18 15 12 9 6"/>',
  'chevron-down': '<polyline points="6 9 12 15 18 9"/>',
```

After:

```typescript
  'chevron-right': '<polyline points="9 18 15 12 9 6"/>',
  'chevron-left': '<polyline points="15 18 9 12 15 6"/>',
  'chevron-down': '<polyline points="6 9 12 15 18 9"/>',
```

(Exact mirror of `chevron-right`: every x coordinate reflected as 24 − x. Nothing else in the file changes.)

**New test file** `app/ui/src/shared/components/ui-icon.test.ts` — complete content:

```typescript
// shared/components/ui-icon.test.ts
//
// bun tests for the inline SVG icon registry. Uses the shared
// happy-dom shim; verifies registry membership and rendered markup.

import { installDom } from '@/testing/dom';
import { describe, expect, test } from 'bun:test';

// Register the DOM globals before lit and the component are imported.
installDom();

const { ICON_NAMES, UiIcon } = await import('./ui-icon');
type IconName = (typeof ICON_NAMES)[number];

describe('ui-icon', () => {
  test('registry contains the chevron-left icon', () => {
    expect(ICON_NAMES).toContain('chevron-left');
  });

  test('chevron-left renders the mirrored chevron polyline', async () => {
    const icon = new UiIcon();
    icon.name = 'chevron-left';
    document.body.appendChild(icon);
    await icon.updateComplete;
    const polyline = icon.shadowRoot!.querySelector('polyline');
    expect(polyline).not.toBeNull();
    expect(polyline!.getAttribute('points')).toBe('15 18 9 12 15 6');
    icon.remove();
  });

  test('unknown names render nothing', async () => {
    const icon = new UiIcon();
    icon.name = 'nope' as unknown as IconName;
    document.body.appendChild(icon);
    await icon.updateComplete;
    expect(icon.shadowRoot!.querySelector('svg')).toBeNull();
    icon.remove();
  });
});
```

**Verify:**
```bash
cd app/ui
bun test src/shared/components/ui-icon.test.ts
```
**Commit:** `feat(ui): add chevron-left icon to ui-icon registry`

---

## Batch 2: The ribbon component (1 implementer)

### Task 2.1: Rewrite `version-timeline` as a single-row arrow ribbon
**File:** `app/ui/src/features/versions/components/version-timeline.ts`
**Test:** `app/ui/src/features/versions/components/version-timeline.test.ts` (new)
**Depends:** 1.1 (template renders `<ui-icon name="chevron-left">`; `name` is typed `IconName`)

**Public API is unchanged:** `versions` and `activeVersion` properties, `version-selected` event, `VersionSelectedEvent` type, `version-timeline` tag name, and the `features/versions/index.ts` exports all stay exactly as they are. `atlas-page.ts` is NOT touched.

Replace the ENTIRE file with:

```typescript
// app/ui/src/features/versions/components/version-timeline.ts
//
// Bottom strip of the atlas screen: a single-row ribbon of version
// chips (one per imported version, in API order) with the active
// version highlighted. The ribbon never wraps — when the chips
// overflow the available width, chevron arrows appear on both sides
// and scroll the track horizontally (click = one smooth step,
// press-and-hold = slow continuous drift). Clicking a chip asks the
// page to display that version.

import { LitElement, css, html, nothing } from 'lit';
import { customElement, property, state } from 'lit/decorators.js';
import { localized, msg } from '@lit/localize';
import type { VersionView } from '@/shared/types/atlas';
import '@/shared/components/ui-icon';

/** Fired when the user picks a version chip. */
export type VersionSelectedEvent = CustomEvent<{ label: string }>;

/** Click step size as a fraction of the visible track width. */
const CLICK_STEP = 0.8;

/** Press-and-hold drift speed (px/s). */
const DRIFT_SPEED = 60;

/** Pointer must rest this long (ms) before the drift loop starts, so
    a quick click stays a click instead of a micro-drift. */
const HOLD_DELAY = 250;

@customElement('version-timeline')
@localized()
export class VersionTimeline extends LitElement {
  /** Available versions in API order. */
  @property({ attribute: false }) versions: VersionView[] = [];

  /** Label of the currently displayed version. */
  @property({ attribute: false }) activeVersion: string | null = null;

  /** Track overflows horizontally → chevron arrows are rendered. */
  @state() private _overflowing = false;

  /** Track is at (or past) its left scroll edge → left arrow disabled. */
  @state() private _atStart = true;

  /** Track is at (or past) its right scroll edge → right arrow disabled. */
  @state() private _atEnd = false;

  private _track: HTMLElement | null = null;
  private _resizeObserver: ResizeObserver | null = null;
  private _holdTimer: ReturnType<typeof setTimeout> | null = null;
  private _driftRaf: number | null = null;
  private _driftLast: number | null = null;
  /** A hold actually moved the track → suppress the trailing click. */
  private _drifted = false;

  connectedCallback(): void {
    super.connectedCallback();
    // Re-attach after a detach/reattach cycle (disconnectedCallback
    // tears the observer down).
    if (this._resizeObserver && this._track) {
      this._resizeObserver.observe(this._track);
    }
  }

  disconnectedCallback(): void {
    super.disconnectedCallback();
    this._cancelHold();
    this._stopDrift();
    this._resizeObserver?.disconnect();
    this._resizeObserver = null;
  }

  protected updated(changed: Map<string, unknown>): void {
    this._track ??= this.renderRoot.querySelector<HTMLElement>('.track');
    this._ensureResizeObserver();
    this._updateOverflow();
    if (changed.has('versions') || changed.has('activeVersion')) {
      this._scrollActiveChipIntoView(changed.has('versions'));
    }
  }

  render() {
    if (this.versions.length === 0) {
      return html`<span class="none">${msg('No versions imported yet.')}</span>`;
    }

    return html`
      <div class="wrap">
        ${this._overflowing ? this.renderArrow('left') : nothing}
        <div
          class="track"
          role="tablist"
          aria-label=${msg('Versions')}
          @scroll=${() => this._updateOverflow()}
        >
          <ui-icon name="clock" size="14"></ui-icon>
          ${this.versions.map((version) => this.renderChip(version))}
        </div>
        ${this._overflowing ? this.renderArrow('right') : nothing}
      </div>
    `;
  }

  private renderArrow(side: 'left' | 'right') {
    const direction = side === 'left' ? -1 : 1;
    return html`
      <button
        class="scroll-arrow ${side}"
        type="button"
        aria-label=${side === 'left'
          ? msg('Scroll versions left')
          : msg('Scroll versions right')}
        ?disabled=${side === 'left' ? this._atStart : this._atEnd}
        @pointerdown=${() => this._onArrowPointerdown(direction)}
        @pointerup=${() => this._onArrowRelease()}
        @pointerleave=${() => this._onArrowRelease()}
        @pointercancel=${() => this._onArrowRelease()}
        @click=${() => this._onArrowClick(direction)}
      >
        <ui-icon
          name=${side === 'left' ? 'chevron-left' : 'chevron-right'}
          size="14"
        ></ui-icon>
      </button>
    `;
  }

  private renderChip(version: VersionView) {
    const active = version.label === this.activeVersion;
    return html`
      <button
        class="chip ${active ? 'active' : ''}"
        role="tab"
        aria-selected=${active ? 'true' : 'false'}
        title=${version.source}
        data-label=${version.label}
        @click=${() => this.emitSelect(version.label)}
      >
        ${version.label}
      </button>
    `;
  }

  private emitSelect(label: string): void {
    this.dispatchEvent(
      new CustomEvent('version-selected', {
        detail: { label },
        bubbles: true,
        composed: true,
      })
    );
  }

  // -- Overflow state -------------------------------------------------

  private _ensureResizeObserver(): void {
    if (
      this._resizeObserver ||
      !this._track ||
      typeof ResizeObserver === 'undefined'
    ) {
      return;
    }
    this._resizeObserver = new ResizeObserver(() => this._updateOverflow());
    this._resizeObserver.observe(this._track);
  }

  private _updateOverflow(): void {
    const track = this._track;
    if (!track) {
      this._applyOverflowState(false, true, false);
      return;
    }
    const max = Math.max(track.scrollWidth - track.clientWidth, 0);
    this._applyOverflowState(
      track.scrollWidth > track.clientWidth,
      track.scrollLeft <= 0,
      track.scrollLeft >= max
    );
  }

  /** Only touch state that actually changed, so the post-`updated`
      re-render converges instead of looping. */
  private _applyOverflowState(
    overflowing: boolean,
    atStart: boolean,
    atEnd: boolean
  ): void {
    if (this._overflowing !== overflowing) this._overflowing = overflowing;
    if (this._atStart !== atStart) this._atStart = atStart;
    if (this._atEnd !== atEnd) this._atEnd = atEnd;
  }

  // -- Arrow behaviour ------------------------------------------------

  private _onArrowPointerdown(direction: -1 | 1): void {
    this._drifted = false;
    this._holdTimer = setTimeout(() => {
      this._holdTimer = null;
      this._startDrift(direction);
    }, HOLD_DELAY);
  }

  private _onArrowRelease(): void {
    this._cancelHold();
    this._stopDrift();
  }

  private _onArrowClick(direction: -1 | 1): void {
    // A press-and-hold already scrolled the track; don't add a smooth
    // step on top of it when the pointer is released.
    if (this._drifted) {
      this._drifted = false;
      return;
    }
    const track = this._track;
    if (!track) return;
    track.scrollBy({
      left: direction * track.clientWidth * CLICK_STEP,
      behavior: 'smooth',
    });
  }

  private _startDrift(direction: -1 | 1): void {
    this._stopDrift();
    this._driftLast = null;
    const step = (now: number): void => {
      const dt =
        this._driftLast === null
          ? 0
          : Math.min(Math.max(now - this._driftLast, 0) / 1000, 0.1);
      this._driftLast = now;
      const track = this._track;
      if (track) {
        const before = track.scrollLeft;
        track.scrollLeft = before + direction * DRIFT_SPEED * dt;
        if (track.scrollLeft !== before) {
          this._drifted = true;
          this._updateOverflow();
        }
        // Reached the edge: stop the loop. A disabled arrow no longer
        // receives pointerup, so the loop must end itself.
        const max = track.scrollWidth - track.clientWidth;
        if (
          (direction === 1 && track.scrollLeft >= max) ||
          (direction === -1 && track.scrollLeft <= 0)
        ) {
          this._driftRaf = null;
          return;
        }
      }
      this._driftRaf = requestAnimationFrame(step);
    };
    this._driftRaf = requestAnimationFrame(step);
  }

  private _stopDrift(): void {
    if (this._driftRaf !== null) {
      cancelAnimationFrame(this._driftRaf);
      this._driftRaf = null;
    }
    this._driftLast = null;
  }

  private _cancelHold(): void {
    if (this._holdTimer !== null) {
      clearTimeout(this._holdTimer);
      this._holdTimer = null;
    }
  }

  // -- Active chip visibility ------------------------------------------

  /** Scroll the active chip into view. `reset` (versions list changed,
      e.g. project switch) also re-anchors when there is no active
      version by returning to the start of the track. */
  private _scrollActiveChipIntoView(reset: boolean): void {
    const track = this._track;
    if (!track) return;
    let chip: HTMLButtonElement | null = null;
    if (this.activeVersion) {
      for (const candidate of this.renderRoot.querySelectorAll<HTMLButtonElement>(
        '.chip'
      )) {
        if (candidate.dataset.label === this.activeVersion) {
          chip = candidate;
          break;
        }
      }
    }
    if (chip) {
      chip.scrollIntoView({ block: 'nearest', inline: 'nearest' });
    } else if (reset) {
      track.scrollLeft = 0;
    }
    this._updateOverflow();
  }

  static styles = css`
    :host {
      display: block;
      min-width: 0;
    }

    .wrap {
      display: flex;
      align-items: center;
      gap: 0.25rem;
      min-width: 0;
    }

    .scroll-arrow {
      flex: none;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      width: 1.5rem;
      height: 1.5rem;
      padding: 0;
      border: 1px solid var(--theme-color-border);
      border-radius: 999px;
      background: var(--theme-color-surface-raised);
      color: var(--theme-color-text-secondary);
      cursor: pointer;
      user-select: none;
      touch-action: none;
    }

    .scroll-arrow:hover {
      border-color: var(--theme-color-border-strong);
      color: var(--theme-color-text-primary);
    }

    .scroll-arrow:disabled {
      opacity: 0.4;
      cursor: default;
    }

    .track {
      display: flex;
      align-items: center;
      gap: 0.375rem;
      flex-wrap: nowrap;
      overflow-x: auto;
      min-width: 0;
      flex: 1;
      color: var(--theme-color-text-muted);
      /* Arrows are the primary affordance; native scrolling (trackpad /
         wheel) still works but the scrollbar itself is invisible. */
      scrollbar-width: none;
    }

    .track::-webkit-scrollbar {
      display: none;
    }

    .chip {
      padding: 0.25rem 0.625rem;
      border: 1px solid var(--theme-color-border);
      border-radius: 999px;
      background: var(--theme-color-surface-raised);
      color: var(--theme-color-text-secondary);
      font: inherit;
      font-size: 0.8125rem;
      cursor: pointer;
      flex: none;
    }

    .chip:hover {
      border-color: var(--theme-color-border-strong);
      color: var(--theme-color-text-primary);
    }

    .chip.active {
      border-color: var(--theme-color-primary);
      background: var(--theme-color-primary-soft);
      color: var(--theme-color-primary);
      font-weight: 500;
    }

    .none {
      font-size: 0.8125rem;
    }
  `;
}

declare global {
  interface HTMLElementTagNameMap {
    'version-timeline': VersionTimeline;
  }
}
```

Implementation notes (design gaps filled, for the implementer):
- `flex: none` on chips + `flex: 1; min-width: 0` on the track is what makes the track overflow internally instead of stretching the page row — the `auto` grid row in `atlas-page.ts` stays single-line height with zero edits there.
- `data-label` attribute on chips enables label-based lookup without `CSS.escape` (labels are arbitrary user strings).
- The `@scroll` listener on the track doubles as the re-evaluation hook the tests use (happy-dom's ResizeObserver never fires).

**New test file** `app/ui/src/features/versions/components/version-timeline.test.ts` — complete content (covers the design's Testing Strategy items 1–6; item 7 is the Batch 4 full-suite run):

```typescript
// features/versions/components/version-timeline.test.ts
//
// bun tests for the version timeline ribbon: single-row track,
// overflow-driven chevron arrows, click/hold scrolling and active-chip
// auto-scroll. Uses the shared happy-dom shim. happy-dom performs no
// layout, so scrollWidth/clientWidth are stubbed on the track element,
// scrollIntoView is spied (happy-dom's is a no-op), and
// requestAnimationFrame is captured and pumped manually.

import { installDom } from '@/testing/dom';
import { describe, expect, test } from 'bun:test';
import type { VersionView } from '@/shared/types/atlas';

// Register the DOM globals before lit and the component are imported.
installDom();

const { VersionTimeline } = await import('./version-timeline');

type Timeline = InstanceType<typeof VersionTimeline>;

const versions: VersionView[] = [
  { label: 'v1', source: 'git', createdAt: '2024-01-01' },
  { label: 'v2', source: 'git', createdAt: '2024-01-02' },
  { label: 'v3', source: 'git', createdAt: '2024-01-03' },
];

const makeTimeline = async (
  list: VersionView[] = versions,
  active: string | null = null
): Promise<Timeline> => {
  const timeline = new VersionTimeline();
  timeline.versions = list;
  timeline.activeVersion = active;
  document.body.appendChild(timeline);
  await timeline.updateComplete;
  return timeline;
};

const trackOf = (timeline: Timeline): HTMLElement =>
  timeline.shadowRoot!.querySelector<HTMLElement>('.track')!;

const arrowOf = (
  timeline: Timeline,
  side: 'left' | 'right'
): HTMLButtonElement =>
  timeline.shadowRoot!.querySelector<HTMLButtonElement>(
    `.scroll-arrow.${side}`
  )!;

/** Stub layout metrics on the track (happy-dom has no layout engine). */
const stubMetrics = (
  timeline: Timeline,
  scrollWidth: number,
  clientWidth: number,
  scrollLeft = 0
): void => {
  const track = trackOf(timeline);
  Object.defineProperty(track, 'scrollWidth', {
    value: scrollWidth,
    configurable: true,
  });
  Object.defineProperty(track, 'clientWidth', {
    value: clientWidth,
    configurable: true,
  });
  track.scrollLeft = scrollLeft;
};

/** Re-evaluate overflow state the way a real scroll would. */
const reflow = async (timeline: Timeline): Promise<void> => {
  trackOf(timeline).dispatchEvent(new Event('scroll'));
  await timeline.updateComplete;
};

/** Manual rAF pump: captures callbacks, fires them with fake
    timestamps. install() returns a restore function — always call it
    so the override doesn't leak into other test files (bun's module
    cache is process-wide). */
const makeRafPump = (): { install: () => () => void; advance: (ms: number) => void } => {
  let now = 1000;
  let nextId = 1;
  let frames: Array<{ id: number; due: number; cb: (t: number) => void }> = [];
  const install = (): (() => void) => {
    const previousRaf = globalThis.requestAnimationFrame;
    const previousCancel = globalThis.cancelAnimationFrame;
    globalThis.requestAnimationFrame = ((cb: (t: number) => void) => {
      const id = nextId++;
      frames.push({ id, due: now + 16, cb });
      return id;
    }) as typeof globalThis.requestAnimationFrame;
    globalThis.cancelAnimationFrame = ((id: number) => {
      frames = frames.filter((f) => f.id !== id);
    }) as typeof globalThis.cancelAnimationFrame;
    return () => {
      globalThis.requestAnimationFrame = previousRaf;
      globalThis.cancelAnimationFrame = previousCancel;
      frames = [];
    };
  };
  const advance = (ms: number): void => {
    const deadline = now + ms;
    for (;;) {
      frames.sort((a, b) => a.due - b.due);
      const next = frames[0];
      if (!next || next.due > deadline) break;
      frames.shift();
      now = next.due;
      next.cb(now);
    }
    now = deadline;
  };
  return { install, advance };
};

/** Wait out the 250 ms hold threshold with real time. */
const wait = (ms: number): Promise<void> =>
  new Promise((resolve) => setTimeout(resolve, ms));

describe('version-timeline', () => {
  test('no versions renders the empty message and no arrows', async () => {
    const timeline = await makeTimeline([]);
    expect(timeline.shadowRoot!.textContent).toContain(
      'No versions imported yet.'
    );
    expect(timeline.shadowRoot!.querySelector('.scroll-arrow')).toBeNull();
  });

  test('chips render in a single non-wrapping track', async () => {
    const timeline = await makeTimeline(versions, 'v2');
    expect(timeline.shadowRoot!.querySelectorAll('.track .chip')).toHaveLength(3);
    expect(timeline.shadowRoot!.querySelector('.chip.active')!.textContent).toBe(
      'v2'
    );
  });

  test('arrows render only when the track overflows', async () => {
    const timeline = await makeTimeline();
    // happy-dom reports scrollWidth = clientWidth = 0 → no overflow.
    expect(timeline.shadowRoot!.querySelector('.scroll-arrow')).toBeNull();

    stubMetrics(timeline, 1000, 400);
    await reflow(timeline);
    expect(timeline.shadowRoot!.querySelectorAll('.scroll-arrow')).toHaveLength(2);
  });

  test('arrows disable at their scroll edges', async () => {
    const timeline = await makeTimeline();
    stubMetrics(timeline, 1000, 400, 0);
    await reflow(timeline);
    expect(arrowOf(timeline, 'left').disabled).toBe(true);
    expect(arrowOf(timeline, 'right').disabled).toBe(false);

    stubMetrics(timeline, 1000, 400, 600);
    await reflow(timeline);
    expect(arrowOf(timeline, 'left').disabled).toBe(false);
    expect(arrowOf(timeline, 'right').disabled).toBe(true);
  });

  test('clicking the right arrow scrolls by ~80% of the visible width', async () => {
    const timeline = await makeTimeline();
    stubMetrics(timeline, 1000, 400, 0);
    await reflow(timeline);

    arrowOf(timeline, 'right').click();
    expect(trackOf(timeline).scrollLeft).toBeCloseTo(320, 0);

    arrowOf(timeline, 'left').click();
    expect(trackOf(timeline).scrollLeft).toBeCloseTo(0, 0);
  });

  test('press-and-hold drifts the track; release stops it and suppresses the click', async () => {
    const pump = makeRafPump();
    const restore = pump.install();
    try {
      const timeline = await makeTimeline();
      stubMetrics(timeline, 1000, 400, 0);
      await reflow(timeline);
      const right = arrowOf(timeline, 'right');

      right.dispatchEvent(new PointerEvent('pointerdown'));
      await wait(300); // exceed HOLD_DELAY so the drift loop starts

      pump.advance(1000); // ~1 s of drift at 60 px/s
      const drifted = trackOf(timeline).scrollLeft;
      expect(drifted).toBeGreaterThan(0);

      right.dispatchEvent(new PointerEvent('pointerup'));
      const stopped = trackOf(timeline).scrollLeft;
      pump.advance(1000);
      expect(trackOf(timeline).scrollLeft).toBe(stopped);

      // The trailing click after a hold must not add a smooth step.
      right.click();
      expect(trackOf(timeline).scrollLeft).toBe(stopped);
    } finally {
      restore();
    }
  });

  test('drift stops on its own at the scroll edge', async () => {
    const pump = makeRafPump();
    const restore = pump.install();
    try {
      const timeline = await makeTimeline();
      stubMetrics(timeline, 1000, 400, 590); // 10 px from the right edge
      await reflow(timeline);
      const right = arrowOf(timeline, 'right');

      right.dispatchEvent(new PointerEvent('pointerdown'));
      await wait(300);
      pump.advance(2000); // far more drift than the 10 px remaining

      expect(trackOf(timeline).scrollLeft).toBe(600);
      expect(arrowOf(timeline, 'right').disabled).toBe(true);
    } finally {
      restore();
    }
  });

  test('activeVersion change scrolls the active chip into view', async () => {
    const timeline = await makeTimeline(versions, 'v1');
    const calls: unknown[] = [];
    const chip = timeline.shadowRoot!.querySelector<HTMLButtonElement>(
      'button.chip[data-label="v3"]'
    )!;
    chip.scrollIntoView = (((options: unknown) => {
      calls.push(options);
    }) as never) as typeof chip.scrollIntoView;

    timeline.activeVersion = 'v3';
    await timeline.updateComplete;

    expect(calls).toHaveLength(1);
    expect(calls[0]).toEqual({ block: 'nearest', inline: 'nearest' });
  });

  test('replacing versions re-anchors the scroll on the active chip', async () => {
    const timeline = await makeTimeline(versions, 'v2');
    const calls: unknown[] = [];
    const chip = timeline.shadowRoot!.querySelector<HTMLButtonElement>(
      'button.chip[data-label="v2"]'
    )!;
    chip.scrollIntoView = (((options: unknown) => {
      calls.push(options);
    }) as never) as typeof chip.scrollIntoView;

    timeline.versions = [
      ...versions,
      { label: 'v4', source: 'git', createdAt: '2024-01-04' },
    ];
    await timeline.updateComplete;

    expect(calls.length).toBeGreaterThan(0);
    expect(calls[0]).toEqual({ block: 'nearest', inline: 'nearest' });
  });

  test('chip click still emits version-selected (public API unchanged)', async () => {
    const timeline = await makeTimeline(versions, null);
    const events: CustomEvent[] = [];
    timeline.addEventListener('version-selected', (e) =>
      events.push(e as CustomEvent)
    );
    timeline
      .shadowRoot!.querySelector<HTMLButtonElement>('button.chip[data-label="v2"]')!
      .click();
    expect(events).toHaveLength(1);
    expect(events[0].detail).toEqual({ label: 'v2' });
    expect(events[0].bubbles).toBe(true);
    expect(events[0].composed).toBe(true);
  });

  test('disconnectedCallback cancels a running drift loop', async () => {
    const pump = makeRafPump();
    const restore = pump.install();
    try {
      const timeline = await makeTimeline();
      stubMetrics(timeline, 1000, 400, 0);
      await reflow(timeline);

      arrowOf(timeline, 'right').dispatchEvent(new PointerEvent('pointerdown'));
      await wait(300);
      timeline.remove(); // disconnectedCallback must stop the drift

      const at = trackOf(timeline).scrollLeft;
      pump.advance(1000);
      expect(trackOf(timeline).scrollLeft).toBe(at);
    } finally {
      restore();
    }
  });
});
```

Test notes for the implementer:
- `stubMetrics` + `reflow` is the standard pattern here: happy-dom's `ResizeObserver` never fires its callback, so tests drive re-evaluation through the track's `scroll` listener, exactly like a real user scroll would.
- The click test works because happy-dom's `Element.scrollBy({ left })` synchronously updates `scrollLeft` (verified in `node_modules/happy-dom/lib/nodes/element/Element.js`).
- The `scrollIntoView` spy is installed on the individual chip element (own property shadows the prototype's no-op).
- `makeRafPump().install()` returns a restore function; every rAF-dependent test restores in a `finally` so the `globalThis` override cannot leak into other suites.

**Verify:**
```bash
cd app/ui
bun test src/features/versions/components/version-timeline.test.ts
bun test src/pages/atlas-page.test.ts   # public API untouched → still green
bun run build                            # tsc + vite green
```
**Commit:** `feat(ui): single-row version ribbon with overflow chevron arrows`

---

## Batch 3: Localization for the new arrow labels (1 implementer)

### Task 3.1: Extract and translate the two new arrow aria-labels
**File:** `app/ui/xliff/ru.xlf`
**Test:** none (i18n data — verified by build)
**Depends:** 2.1 (the `msg('Scroll versions left'/'Scroll versions right')` calls must exist for extract to pick them up)

```bash
cd app/ui
bun run i18n:extract
```

`lit-localize extract` merges the two new messages into `xliff/ru.xlf` (existing translations are preserved). Then open `xliff/ru.xlf`, find the two new trans-units — the ones whose `<source>` is `Scroll versions left` and `Scroll versions right` (their `id`s are generated hashes, e.g. `<trans-unit id="sXXXXXXXXXXXXXXXX">`) — and add `<target>` elements:

```xml
<trans-unit id="sXXXXXXXXXXXXXXXX">
  <source>Scroll versions left</source>
  <target>Прокрутить версии влево</target>
</trans-unit>
<trans-unit id="sYYYYYYYYYYYYYYYY">
  <source>Scroll versions right</source>
  <target>Прокрутить версии вправо</target>
</trans-unit>
```

**Verify:**
```bash
cd app/ui
grep -A1 '<source>Scroll versions left</source>' xliff/ru.xlf    # target line present
grep -A1 '<source>Scroll versions right</source>' xliff/ru.xlf   # target line present
bun run build                                                     # i18n:build + tsc + vite all green
```
**Commit:** `i18n(ui): translate version ribbon arrow labels to Russian`

---

## Batch 4: Final verification

### Task 4.1: Full suite, build, and API-freeze grep
**File:** none (verification only — no commit)
**Depends:** 1.1, 2.1, 3.1 (all)

```bash
cd app/ui

# 1. Full frontend build (i18n:build + tsc + vite)
bun run build

# 2. Whole test suite — existing suites must pass unchanged
bun test

# 3. Public API freeze: the component still declares exactly these
#    properties/event and atlas-page.ts is byte-identical in its
#    version-timeline usage.
grep -n "@property" src/features/versions/components/version-timeline.ts
#    expect exactly two: versions, activeVersion
grep -n "version-selected" src/features/versions/components/version-timeline.ts
grep -n "version-timeline" src/pages/atlas-page.ts   # usage unchanged (lines ~305-309)
```

Expected: `bun test` passes all suites (existing `atlas-page`, `colour-picker`, canvas/outliner/inspector suites plus the two new ones), build is green, and the greps confirm the API freeze.

**Manual checklist (needs a running browser, not automatable here):**
- With many versions imported: single row, no visible scrollbar, chevrons on both sides; chevrons disappear entirely when chips fit.
- Click a chevron: one smooth ~80%-viewport step; at either edge the arrow dims/disables.
- Press and hold a chevron: slow continuous drift (~60 px/s); releasing anywhere stops it; a held release does not double-scroll.
- Switching the active version from elsewhere (e.g. an import completing) scrolls the active chip into view; switching projects re-anchors the ribbon.
- The atlas canvas above the timeline is never covered, regardless of version count.

**Commit:** none (verification gate)

---

## Out of scope / explicitly unchanged

- `app/ui/src/pages/atlas-page.ts` — **no changes** (design constraint); its `auto` grid row stays single-line because the ribbon never wraps.
- `app/ui/src/features/versions/index.ts` — exports unchanged (`VersionTimeline`, `VersionSelectedEvent`).
- `app/ui/src/pages/atlas.controller.ts` and the API layer — untouched (presentation-only change).
- Public component API — `versions`, `activeVersion`, `version-selected` event, tag name, and event detail shape all preserved.
- `app/ui/dist/` — build output; regenerated by `bun run build`, never hand-edited.
