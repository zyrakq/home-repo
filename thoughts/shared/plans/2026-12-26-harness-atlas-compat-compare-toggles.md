# harness-atlas: compat panel toggle, in-center placement, pressed button states — Implementation Plan

**Goal:** Add a persisted compat-panel toggle button to the version timeline, move the compat panel from a full-width grid row into the bottom of the `.center` block, and give `ui-button` a shared pressed (`aria-pressed`) visual state used by the compare and compat buttons.

**Architecture:** Controller-owned `compatOpen` flag in `AtlasController` (persisted `atlas-compat-open`), a derived `anyCompareActive` getter, and a `toggleCompareButton()` exit router. `version-timeline` renders a new "Compatibility" `ui-button` dispatching `compat-toggle`. `atlas-page` drops the `.with-compat` grid variant, renders the panel inside `.center` (flex column, capped height), and wires the new events. `ui-button` gains a reflected `aria-pressed` attribute with pressed styling mirroring the existing `.activity-button[aria-pressed='true']` convention.

**Design:** `thoughts/shared/designs/2026-12-26-harness-atlas-compat-compare-toggles-design.md` (validated)

**Target repo:** `/home/archuser/projects/home-repo/collection/project-stack-collection/stacks/tools/harness-atlas`
All paths below are relative to that repo root. UI sources live under `app/ui/src/`.

---

## Executor constraints (CRITICAL — read first)

- Commits happen ONLY inside the harness-atlas repo (`git -C .../harness-atlas ...`). NEVER commit in `home-repo`. NEVER push.
- Commit style: conventional commits (`feat(ui): ...`, `chore(i18n): ...`, `test(ui): ...`).
- NEVER hand-edit `app/ui/src/features/localization/generated/` — it is produced by `bun i18n:build`.
- Tests run with Bun from `app/ui/`: `cd app/ui && bun test <path>`. There is no `test` npm script; call `bun test` directly.
- i18n workflow: `cd app/ui && bun i18n:extract` → add ru `<target>` entries in `app/ui/xliff/ru.xlf` → `bun i18n:build`.
- TDD: write/extend the test first, verify it fails, implement, verify it passes.
- `compat-panel.ts` internals are UNCHANGED (self-fetch, collapse toggle with `atlas-compat-collapsed`, tooltips). Only its container context moves.

## Verified codebase facts (anchors for implementers)

- `app/ui/src/shared/components/ui-button.ts` — Lit form-associated button; variants `primary|secondary|danger|ghost|danger-ghost`, sizes `sm|md`; inner `<button part="button">` at ~line 48; variant CSS blocks at lines 128–206. NO existing test file — create `ui-button.test.ts`.
- `app/ui/src/pages/atlas.controller.ts` — `compareActive` (line ~198), `compareA/compareB` (~200–202), `compatFocusVersion` getter (~206–215), `compareSource: 'component' | 'file' | null` (~299), `toggleCompare()` (~504), `setCompareVersion()` (~522), `exitCompare()` (~600), `startFileCompare()` (~622), `pickFileCompareVersion()` (~639), `exitFileCompare()` (~672). Constructor at ~359–369.
- `app/ui/src/features/versions/components/version-timeline.ts` — props `versions/activeVersion/addDisabled/compareActive/compareA/compareB` (lines 69–88); `render()` (~171–210) places `renderCompareButton()` then `renderAddButton()` after the track; `renderCompareButton()` (~254–266) gates on `this.versions.length < 2`, label `this.compareActive ? msg('Exit compare') : msg('Compare')`, emits `compare-toggle` via `emitCompareToggle()` (~333); CSS rule `.add-version, .compare-toggle { flex: none; }` (~712).
- `app/ui/src/pages/atlas-page.ts` — `showCompat` getter (~92), `renderCompatPanel()` (~98–111) rendering `<div class="compat"><compat-panel .project .version>`, layout div `<div class="layout ${this.showCompat ? 'with-compat' : ''}">` (~145), timeline wiring (~484–496) with `@compare-toggle=${this.onCompareToggle}` / `@compare-pick=${this.onComparePick}`, CSS `.layout` (~656), `.layout.with-compat` (~673–679), `.compat` grid-area rule (~681–689), `.center` (~691–704), `.activity-button[aria-pressed='true']` pressed pattern (~792–796).
- `app/ui/src/features/versions/components/compat-panel.ts` — `COLLAPSED_STORAGE_KEY = 'atlas-compat-collapsed'` (line 38); props `project`, `version`; heading `msg('Compatibility')` (line 536) — the new button label reuses this exact source string, so no new entry for it.
- Tests: `bun:test` (`describe/expect/test/mock`) + shared happy-dom shim `import { installDom } from '@/testing/dom'; installDom();` — copy the exact import/installDom ordering and the `attachInternals` → `{ form: null }` stub pattern from `app/ui/src/pages/atlas-page.test.ts` (happy-dom lacks `ElementInternals`; `ui-button` reads `this.attachInternals()` at construction).
- Existing test files to UPDATE: `app/ui/src/pages/atlas-page.test.ts`, `app/ui/src/pages/atlas.controller.test.ts`, `app/ui/src/features/versions/components/version-timeline.test.ts`. NEW: `app/ui/src/shared/components/ui-button.test.ts`.
- Dev server: repo-root `.justfile` — `just run` (cargo, serves `0.0.0.0:4100`), `just ui-build`, `just ui-watch`, `just kill` (frees ports 4100/4000).

---

## Dependency Graph

```
Batch 1 (parallel): 1.1 ui-button pressed state, 1.2 controller compatOpen/anyCompare [no deps]
Batch 2 (parallel): 2.1 version-timeline buttons [dep: 1.1],
                     2.2 atlas-page layout + wiring [dep: 1.1, 1.2],
                     2.3 i18n ru targets [dep: 2.1, 2.2 — after all msg() strings exist]
Batch 3 (sequential): 3.1 full suite + build + manual dev-server verification
```

---

## Batch 1: Foundation (parallel — 2 implementers)

### Task 1.1: ui-button pressed state
**File:** `app/ui/src/shared/components/ui-button.ts`
**Test:** `app/ui/src/shared/components/ui-button.test.ts` (NEW)
**Depends:** none

**Test (write first — copy-paste ready; mirror the import ordering + `attachInternals` stub from `atlas-page.test.ts`):**

```typescript
// app/ui/src/shared/components/ui-button.test.ts
import { describe, expect, test } from 'bun:test';
import { installDom } from '@/testing/dom';
installDom();
// (keep the element import AFTER installDom exactly as atlas-page.test.ts does)
import './ui-button';
import type { UiButton } from './ui-button';

// happy-dom has no ElementInternals: stub attachInternals before upgrade,
// same shim pattern as atlas-page.test.ts.
const stubInternals = (el: UiButton) => {
  (el as unknown as { attachInternals: () => unknown }).attachInternals =
    () => ({ form: null });
};

const makeButton = async (): Promise<UiButton> => {
  const el = document.createElement('ui-button') as UiButton;
  stubInternals(el);
  document.body.appendChild(el);
  await el.updateComplete;
  return el;
};

describe('ui-button pressed state', () => {
  test('reflects aria-pressed on the host when pressed', async () => {
    const el = await makeButton();
    expect(el.hasAttribute('aria-pressed')).toBe(false); // default: not pressed
    el.pressed = true;
    await el.updateComplete;
    expect(el.getAttribute('aria-pressed')).toBe('true');
    const inner = el.shadowRoot!.querySelector('button')!;
    expect(inner.getAttribute('aria-pressed')).toBe('true');
    el.pressed = false;
    await el.updateComplete;
    expect(el.hasAttribute('aria-pressed')).toBe(false);
  });

  test('pressed styling keys off the host attribute selector', () => {
    // The pressed rule must exist and target :host([aria-pressed='true']).
    const css = (UiButton as unknown as { styles: { cssText: string } }).styles.cssText;
    expect(css).toContain(":host([aria-pressed='true']) button");
  });
});
```

**Implementation:**

1. Add the property after `label` (~line 30):

```typescript
  /** Toggle state for buttons that switch a mode on/off (compare,
   * compat). Reflected as `aria-pressed` so the pressed styling keys
   * off the host attribute — the same convention as
   * `.activity-button[aria-pressed]` in atlas-page. */
  @property({ type: Boolean, reflect: true, attribute: 'aria-pressed' })
  pressed = false;
```

2. In `render()`, add to the inner `<button>` (next to `aria-busy`):

```typescript
        aria-pressed=${this.pressed ? 'true' : 'false'}
```

3. Add to `static styles`, after the `danger-ghost` block (~line 206):

```css
    /* Pressed (toggle-on) state: works across variants; the
       attribute lives on the host so parents can style it too. */
    :host([aria-pressed='true']) button {
      background: var(--theme-color-primary-soft);
      border-color: var(--theme-color-primary);
      color: var(--theme-color-primary);
    }
    :host([aria-pressed='true']) button:hover:not(:disabled) {
      background: var(--theme-color-primary-soft);
      color: var(--theme-color-primary);
    }
```

**Verify:** `cd app/ui && bun test src/shared/components/ui-button.test.ts`
**Commit:** `feat(ui): add aria-pressed toggle state to ui-button`

### Task 1.2: controller — compatOpen, persistence, any-compare flag, exit routing
**File:** `app/ui/src/pages/atlas.controller.ts`
**Test:** `app/ui/src/pages/atlas.controller.test.ts` (update)
**Depends:** none

**Tests to add (follow the existing mock-deps/localStorage patterns in this file):**

- `toggleCompat()` flips `compatOpen` false→true→false and writes `'true'`/`'false'` to `localStorage['atlas-compat-open']`.
- Constructor restore: pre-seed `localStorage` with `'true'` → `compatOpen === true`; seed `'1'`/`'yes'`/garbage → `false` (only the exact string `'true'` restores).
- Persistence failure: stub `localStorage.setItem` to throw → `toggleCompat()` still flips the flag and does not throw (warning logged).
- `anyCompareActive`: false initially; true after `toggleCompare()`; true when only `compareSource === 'file'` (set via `startFileCompare`); false after `exitCompare()` / `exitFileCompare()`.
- `toggleCompareButton()` routing: during file compare (`compareSource === 'file'`) it calls the file-compare exit path (refs cleared, `compareSource` null, `compareActive` left as-is per `exitFileCompare` semantics); otherwise it toggles component compare (`compareActive` flips).

**Implementation:**

1. Module-level constant near the top (after imports):

```typescript
/** localStorage key persisting the compat panel visibility. */
const COMPAT_OPEN_STORAGE_KEY = 'atlas-compat-open';
```

2. Public field next to `panelOpen` (~line 336):

```typescript
  /** Whether the compat panel is shown at the bottom of the center
   * block (persisted best-effort as `atlas-compat-open`). */
  compatOpen = false;
```

3. Constructor: after `host.addController(this);` add `this.restoreCompatOpen();` and the two methods:

```typescript
  /** Best-effort restore of the compat panel visibility: only the
   * exact string 'true' counts as open (mirrors the collapse-key
   * pattern in compat-panel). */
  private restoreCompatOpen(): void {
    try {
      this.compatOpen =
        localStorage.getItem(COMPAT_OPEN_STORAGE_KEY) === 'true';
    } catch {
      // localStorage unavailable — keep the default (closed).
    }
  }

  /** Toggle the compat panel's visibility and persist it best-effort;
   * a save failure never breaks the toggle. */
  toggleCompat(): void {
    this.compatOpen = !this.compatOpen;
    try {
      localStorage.setItem(COMPAT_OPEN_STORAGE_KEY, String(this.compatOpen));
    } catch (err) {
      console.warn('Failed to save compat visibility to localStorage:', err);
    }
    this.requestUpdate();
  }
```

4. Derived getter next to `compatFocusVersion` (~line 215):

```typescript
  /** True while ANY compare mode is active: the component A/B compare
   * or the file compare. Drives the timeline compare button's pressed
   * state and label. */
  get anyCompareActive(): boolean {
    return this.compareActive || this.compareSource === 'file';
  }
```

5. Exit router next to `toggleCompare()` (~line 517):

```typescript
  /** The timeline compare button was clicked: exit whichever compare
   * mode is active (file compare first — it can coexist with
   * compareActive after a component-compare conversion), otherwise
   * toggle the component compare. */
  toggleCompareButton(): void {
    if (this.compareSource === 'file') {
      this.exitFileCompare();
    } else {
      this.toggleCompare();
    }
  }
```

**Verify:** `cd app/ui && bun test src/pages/atlas.controller.test.ts`
**Commit:** `feat(ui): add compatOpen state and any-compare flag to atlas controller`

---

## Batch 2: Components & page (parallel — 3 implementers)

### Task 2.1: version-timeline — compat button + pressed compare button
**File:** `app/ui/src/features/versions/components/version-timeline.ts`
**Test:** `app/ui/src/features/versions/components/version-timeline.test.ts` (update)
**Depends:** 1.1 (uses `ui-button` `pressed`)

**Tests to add (follow existing patterns in this test file):**

- Compat button rendered iff `hasFocusVersion` is true (absent when false), regardless of `versions.length`.
- Compat button `aria-pressed` reflects `compatOpen` (false → attribute absent; true → `'true'`).
- Clicking the compat button dispatches a `compat-toggle` CustomEvent (bubbles, composed, no detail).
- Compare button: `aria-pressed` reflects `anyCompareActive`; label swaps `Compare` ↔ `Exit compare` keyed on `anyCompareActive` (NOT on `compareActive` alone — assert label is "Exit compare" when only `compareSource === 'file'` is simulated via `anyCompareActive=true, compareActive=false`).

**Implementation:**

1. Event type next to `CompareToggleEvent` (~line 33):

```typescript
/** Fired when the user toggles the compat panel on/off (no detail). */
export type CompatToggleEvent = CustomEvent<void>;
```

2. Properties after `compareB` (~line 88):

```typescript
  /** Whether the compat panel is open (drives the compat button's
      pressed state). */
  @property({ type: Boolean }) compatOpen = false;

  /** Whether a focus version exists for the compat panel — the compat
      button renders only then (mirrors the compare button's
      ≥2-versions gating). */
  @property({ type: Boolean }) hasFocusVersion = false;

  /** True while any compare mode (component or file) is active —
      drives the compare button's pressed state and label. */
  @property({ type: Boolean }) anyCompareActive = false;
```

3. In `render()` (~line 205), insert the compat button between compare and add:

```typescript
        ${this.renderCompareButton()}
        ${this.renderCompatButton()}
        ${this.renderAddButton()}
```

4. Rewrite `renderCompareButton()` (~254–266) — gating unchanged, pressed + label keyed on `anyCompareActive`:

```typescript
  /** The compare-mode toggle. Only meaningful with at least two
      versions to diff; pressed while any compare mode (component or
      file) is active. */
  private renderCompareButton() {
    if (this.versions.length < 2) return nothing;
    return html`
      <ui-button
        class="compare-toggle"
        variant="ghost"
        size="sm"
        icon="compare"
        label=${this.anyCompareActive ? msg('Exit compare') : msg('Compare')}
        ?pressed=${this.anyCompareActive}
        @click=${() => this.emitCompareToggle()}
      ></ui-button>
    `;
  }

  /** The compat-panel toggle. Rendered only while a focus version
      exists; pressed while the panel is open. */
  private renderCompatButton() {
    if (!this.hasFocusVersion) return nothing;
    return html`
      <ui-button
        class="compat-toggle"
        variant="ghost"
        size="sm"
        icon="shield"
        label=${msg('Compatibility')}
        title=${msg('Toggle the compatibility panel')}
        ?pressed=${this.compatOpen}
        @click=${() => this.emitCompatToggle()}
      ></ui-button>
    `;
  }
```

> **Icon note:** `icon` must be a valid `IconName` from `app/ui/src/shared/components/ui-icon.ts`. Check that union before committing; if `shield` does not exist, pick the closest existing icon (e.g. a check/puzzle icon) — do NOT add a new icon in this task.

5. Emitter next to `emitCompareToggle()` (~line 340):

```typescript
  /** Toggle the compat panel on/off. */
  private emitCompatToggle(): void {
    this.dispatchEvent(
      new CustomEvent('compat-toggle', {
        bubbles: true,
        composed: true,
      }) as CompatToggleEvent
    );
  }
```

6. CSS: extend the existing rule (~line 712):

```css
    .add-version,
    .compare-toggle,
    .compat-toggle {
      flex: none;
    }
```

**Verify:** `cd app/ui && bun test src/features/versions/components/version-timeline.test.ts`
**Commit:** `feat(ui): add compat toggle button and pressed compare button to version timeline`

### Task 2.2: atlas-page — in-center panel, layout change, event wiring
**File:** `app/ui/src/pages/atlas-page.ts`
**Test:** `app/ui/src/pages/atlas-page.test.ts` (update)
**Depends:** 1.1, 1.2 (uses `pressed`, `compatOpen`, `anyCompareActive`, `toggleCompareButton`)

**Tests to add / adjust (follow existing patterns in this test file):**

- Compat panel renders inside the `.center` block only when `controller.compatOpen === true` AND `compatFocusVersion !== null`; absent otherwise (each condition independently).
- The `.layout` element no longer gets the `with-compat` class (assert `layout.classList.contains('with-compat') === false` in all states).
- `compat-toggle` event from the timeline calls `controller.toggleCompat()` (mock/spy).
- Timeline receives `.compatOpen`, `.hasFocusVersion`, `.anyCompareActive` properties.
- Compare-toggle from the timeline routes through `controller.toggleCompareButton()` (spy asserts the router is used, not `toggleCompare` directly).

**Implementation:**

1. Rename the getter (~line 92) and gate the panel on `compatOpen`:

```typescript
  /** True while a focus version exists for the compat panel — the
      active version normally, the newer compare side while both
      compare sides are designated. */
  private get hasFocusVersion(): boolean {
    return this.controller.compatFocusVersion !== null;
  }

  /** The compat panel at the bottom of the center block, shown only
      while the user opened it AND a focus version exists; the panel
      fetches its own hosts and report. */
  private renderCompatPanel(
    state: AtlasController
  ): TemplateResult | typeof nothing {
    const focus = state.compatFocusVersion;
    if (!state.compatOpen || focus === null) {
      return nothing;
    }
    return html`
      <div class="compat">
        <compat-panel
          .project=${this.projectId}
          .version=${focus}
        ></compat-panel>
      </div>
    `;
  }
```

2. Layout div (~line 145): drop the modifier — `<div class="layout">`.

3. Move `${this.renderCompatPanel(state)}` from its current full-width row position INTO the `.center` div, as the LAST child after the activity bar (i.e. after `</div>` closing `.activity-bar`, before `</div>` closing `.center`).

4. Timeline wiring (~484–496): add properties + event:

```typescript
          <version-timeline
            .versions=${state.versions}
            .activeVersion=${state.activeVersion}
            .compareActive=${state.compareActive}
            .compareA=${state.compareA}
            .compareB=${state.compareB}
            .compatOpen=${state.compatOpen}
            .hasFocusVersion=${this.hasFocusVersion}
            .anyCompareActive=${state.anyCompareActive}
            ?addDisabled=${this.versionImportOpen}
            @version-selected=${this.onVersionSelected}
            @add-version=${this.onAddVersion}
            @compare-toggle=${this.onCompareToggle}
            @compare-pick=${this.onComparePick}
            @compat-toggle=${this.onCompatToggle}
          ></version-timeline>
```

5. Handlers (match the existing arrow-field style of `onCompareToggle`):

```typescript
  private readonly onCompareToggle = (): void => {
    // The pressed compare button must exit whichever compare mode is
    // active (component or file), not blindly toggle the component one.
    this.controller.toggleCompareButton();
  };

  private readonly onCompatToggle = (): void => {
    this.controller.toggleCompat();
  };
```

> If an existing `onCompareToggle` already exists, replace its body with the `toggleCompareButton()` call above (keep the field style consistent with the file).

6. CSS changes:

- DELETE the `.layout.with-compat` block (~lines 670–679) entirely.
- REPLACE the `.compat` grid-area rule (~681–689) with an in-center version:

```css
    /* Compat panel pinned to the bottom of the center block; capped
       so it can never starve the canvas (internal scrolling). */
    .compat {
      flex: none;
      max-height: 40%;
      overflow-y: auto;
      border-top: 1px solid var(--theme-color-border);
      background: var(--theme-color-surface);
    }
```

- `.center` (~691–704): make it a vertical flex column and let the main content take the remaining space:

```css
    .center {
      grid-area: center;
      position: relative;
      display: flex;
      flex-direction: column;
      min-height: 0;
      border: 1px solid var(--theme-color-border);
      border-radius: var(--theme-radius-lg);
      overflow: hidden;
      background: var(--theme-color-surface-sunken);
      box-shadow: var(--theme-elevation-1), var(--theme-highlight);
    }

    /* Main center content (canvas-viewport or source-viewer) fills the
       space above the optional compat panel. */
    .center > canvas-viewport,
    .center > source-viewer {
      flex: 1;
      min-height: 0;
    }
```

  (Remove the old `.center canvas-viewport { height: 100%; }` rule — the flex sizing above replaces it. The absolutely-positioned `.tidy-up` keeps working since `.center` stays `position: relative`.)

**Verify:** `cd app/ui && bun test src/pages/atlas-page.test.ts`
**Commit:** `feat(ui): move compat panel into center block behind a persisted toggle`

### Task 2.3: i18n — extract + ru targets + build
**Files:** `app/ui/xliff/ru.xlf` (edit); generated files via tooling only
**Depends:** 2.1, 2.2 (all `msg()` strings must exist first)

**Steps:**

1. `cd app/ui && bun i18n:extract` — regenerates `xliff/*.xlf` source templates.
2. `git diff -- app/ui/xliff/ru.xlf` — expected NEW message: `Toggle the compatibility panel`. Expected REUSED (already translated, verify present): `Compatibility` (compat-panel heading, line 536), `Compare`, `Exit compare`.
3. In `app/ui/xliff/ru.xlf`, add the `<target>` for the new message:

```xml
<target>Переключить панель совместимости</target>
```

4. `cd app/ui && bun i18n:build` — regenerates `features/localization/generated/` (never hand-edit it).
5. Sanity: `git status` must show generated files updated by the build, not by hand.

**Verify:** `cd app/ui && bun run build` (pre-build runs `i18n:build` + `tsc` — catches missing targets/type errors)
**Commit:** `chore(i18n): add ru translation for the compat toggle tooltip`

---

## Batch 3: Integration verification (sequential)

### Task 3.1: full suite + build + manual dev-server check
**Depends:** 2.1, 2.2, 2.3

1. Full test suite: `cd app/ui && bun test` — all existing + new tests green.
2. Production build: `cd app/ui && bun run build` (i18n:build + tsc + vite).
3. Manual check (ru locale):
   - `just kill` (free ports), then `just ui-build && just run` (or `just ui-watch` for live rebuild).
   - Open `http://localhost:4100`, open a project with ≥2 versions.
   - **Item 1:** Compat panel hidden by default; "Совместимость" button visible in the timeline strip; clicking shows the panel, button becomes pressed; reload → state restored from `atlas-compat-open` (only exact `'true'` reopens).
   - **Item 2:** Panel appears at the bottom of the center block ONLY (under canvas/source-viewer, above timeline), sidebar keeps full height, panel capped ~40% with internal scroll; canvas never shrinks below its flex share.
   - **Item 3:** Compare button shows pressed styling while component compare OR file compare is active (check all three entry points: timeline button, editor compare bar, files-panel file compare); label swaps to "Выход из сравнения" (ru for "Exit compare"); clicking while pressed during file compare exits file compare; compat button pressed styling matches.
   - Compat panel internals unchanged: collapse toggle still persists via `atlas-compat-collapsed`; hosts/report self-fetch still works.
4. `just kill` when done.

**Commit:** none (verification only). Fix-forward with additional conventional commits if issues surface.

---

## Out of scope (explicitly unchanged)

- `app/ui/src/features/versions/components/compat-panel.ts` — no code changes.
- Timeline chip selection, compare-pick flow, side badges A/B, file-compare pickers — untouched.
- `atlas-compat-collapsed` persistence inside the panel — untouched.
