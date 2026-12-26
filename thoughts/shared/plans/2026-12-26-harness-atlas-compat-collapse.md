# Harness Atlas Compat Panel — Collapse Toggle — Implementation Plan

**Goal:** Let users collapse the compat panel to a permanent header row
(title + chevron toggle), persisting the choice in localStorage, so the
panel no longer permanently occupies layout space.

**Design:** `thoughts/shared/designs/2026-12-26-harness-atlas-compat-collapse-design.md`
(validated; component-owned collapse state — `compat-panel.ts` is the only
production file changed).

**Repo:** all work and commits happen in
`collection/project-stack-collection/stacks/tools/harness-atlas`.
Never push. Never commit home-repo files.

**Commit format:** header ≤50 chars, infinitive verb; blank line; past-tense
what block; blank line; present-tense why block; ≤72 chars/line; no bullets.

**Build/test gates:** after every task, from `app/ui`:
`bun test` and `bun run build` must be green (`build` runs
`bun i18n:build && tsc` then the vite build, so tsc type-checks each task).
Cargo is untouched by every task.

---

## Out of Scope

- `app/ui/src/pages/atlas-page.ts` — no changes (the panel element stays
  mounted whenever a version is in focus; the `.with-compat` grid row is
  `auto` and already works for any panel height).
- `app/ui/src/pages/atlas.controller.ts` — no changes (the controller is
  not involved in compat at all).
- `app/src/api/` and `crates/analyzer` (Rust) — no changes.
- No native `<details>` element (the repo has zero usages).
- No verdict-badge summary in the collapsed header (YAGNI per design).
- No fetch skip/cache logic while collapsed (YAGNI per design).
- Any git push, any commit outside the harness-atlas repo.

---

## Task 1: Compat panel — collapse state, header row, persistence

**Files:**
- `app/ui/src/features/versions/components/compat-panel.ts`
- `app/ui/src/features/versions/components/compat-panel.test.ts`

Depends on nothing.

### Change 1 — `app/ui/src/features/versions/components/compat-panel.ts`

Five edits in one file. Line numbers refer to the file before any edit;
apply the edits top-down so later references stay valid.

**1a. Add the `ui-icon` import** directly below line 31
(`import '@/shared/components/ui-spinner';`):

```ts
import '@/shared/components/ui-icon';
```

**1b. Add the storage key constant** directly below the import block
(above the `verdictVariant` doc comment, line 33):

```ts
/** localStorage key persisting the compat panel collapse state across
    sessions (per browser; follows the `atlas-*` key convention of the
    theme). */
export const COLLAPSED_STORAGE_KEY = 'atlas-compat-collapsed';
```

**1c. Extend the file header comment** (lines 3–9): after the sentence
ending `...or the checked tag has no host surface data.` add:

```
// The panel can be collapsed to its header row; the choice persists
// in localStorage.
```

**1d. Add the `collapsed` state field** directly below the
`notFoundReason` field (line 104), above the `fetchToken` field:

```ts
  /** True when everything below the header row is hidden; persisted
      in localStorage and restored on connect. */
  @state() private collapsed = false;
```

**1e. Add the lifecycle override and the collapse methods.**

Insert directly below `willUpdate` (after line 198):

```ts
  override connectedCallback(): void {
    super.connectedCallback();
    this.restoreCollapsed();
  }
```

Insert directly below `reset()` (after line 312), above
`renderNotFound`:

```ts
  /** Restore the collapse state persisted in localStorage (missing
      or invalid values keep the panel expanded). */
  private restoreCollapsed(): void {
    try {
      const saved = localStorage.getItem(COLLAPSED_STORAGE_KEY);
      if (saved === 'true') this.collapsed = true;
    } catch {
      // localStorage unavailable — keep the panel expanded.
    }
  }

  /** Persist the collapse state for the next session (best effort:
      a full or blocked storage only logs a warning). */
  private saveCollapsed(): void {
    try {
      localStorage.setItem(COLLAPSED_STORAGE_KEY, String(this.collapsed));
    } catch (error) {
      console.warn('Failed to save collapse state to localStorage:', error);
    }
  }

  /** Flip the collapse state and persist it. */
  private toggleCollapsed(): void {
    this.collapsed = !this.collapsed;
    this.saveCollapsed();
  }
```

**1f. Replace the whole `render()` method** (lines 330–383) with three
methods — the permanent header row, the header middle content, and the
gated body:

```ts
  render() {
    return html`
      <div class="header">
        <span class="heading">${msg('Compatibility')}</span>
        ${this.renderHeaderMiddle()}
        <button
          class="collapse-toggle"
          @click=${this.toggleCollapsed}
          aria-label=${msg('Toggle compatibility panel')}
          aria-expanded=${this.collapsed ? 'false' : 'true'}
        >
          <ui-icon
            name=${this.collapsed ? 'chevron-down' : 'chevron-up'}
            size="14"
          ></ui-icon>
        </button>
      </div>
      ${this.collapsed ? nothing : this.renderBody()}
    `;
  }

  /** The header middle content — tag select, verdict badge and SDK
      range — shown only in the full-report branch, so the expanded
      appearance is unchanged. */
  private renderHeaderMiddle(): TemplateResult | typeof nothing {
    if (
      this.loading ||
      this.error !== null ||
      this.notFoundReason !== null ||
      this.hosts === null ||
      this.report === null ||
      this.selectedTag === null
    ) {
      return nothing;
    }
    const report = this.report;
    return html`
      <ui-select
        class="tag-select"
        .options=${this.hosts.tags.map((tag) => ({ value: tag, label: tag }))}
        .value=${this.selectedTag}
        @change=${(e: CustomEvent) => {
          this.pickTag((e as CustomEvent<{ value: string }>).detail.value);
        }}
      ></ui-select>
      <ui-badge variant=${verdictVariant(report.verdict)}
        >${verdictLabel(report.verdict)}</ui-badge
      >
      ${report.sdkRange !== null
        ? html`<span class="sdk-range"
            >@opencode/plugin: ${report.sdkRange}</span
          >`
        : nothing}
    `;
  }

  /** Everything below the header row, in every state branch; hidden
      entirely while collapsed. */
  private renderBody(): TemplateResult | typeof nothing {
    if (this.loading) {
      return html`<ui-spinner
        label=${msg('Checking compatibility…')}
      ></ui-spinner>`;
    }
    if (this.error !== null) {
      return html`<p class="error">${this.error}</p>`;
    }
    if (this.notFoundReason !== null) {
      return this.renderNotFound();
    }
    const hosts = this.hosts;
    if (hosts === null) return nothing;
    if (hosts.hostProject === null && hosts.tags.length === 0) {
      return html`<p class="hint">
        ${msg('Designate a host project to check compatibility.')}
      </p>`;
    }
    if (this.report === null || this.selectedTag === null) return nothing;

    const report = this.report;
    return html`
      <ul class="facets">
        ${report.facets.map((facet) => this.renderFacet(facet))}
      </ul>
      ${report.notes.length > 0
        ? html`
            <ul class="notes">
              ${report.notes.map(
                (note) => html`<li class="note">${note}</li>`
              )}
            </ul>
          `
        : nothing}
    `;
  }
```

`renderFacet` (lines 385–418) is unchanged.

**1g. Add the toggle styles** directly below the `.heading` rule
(after line 125):

```css
    .collapse-toggle {
      margin-left: auto;
      display: inline-flex;
      align-items: center;
      justify-content: center;
      padding: 0.125rem;
      border: none;
      background: transparent;
      color: var(--theme-color-text-muted);
      cursor: pointer;
    }
    .collapse-toggle:hover {
      color: var(--theme-color-primary, #ff6b35);
    }
```

(`--theme-color-primary` is the app-wide accent variable; the fallback
matches its usage in `app-component.ts`.)

Notes for the implementer:
- The chevron button mirrors the `locale-switcher` idiom exactly:
  `aria-expanded` plus a `ui-icon` that flips between `chevron-up`
  (expanded) and `chevron-down` (collapsed). Both icon names exist in
  `ui-icon.ts` (lines 33–34, 97–98).
- The restore semantics are deliberately strict: only the exact string
  `'true'` collapses the panel; `'false'`, `'garbage'`, a missing key or
  a thrown read all keep the default expanded state. `saveCollapsed`
  writes `String(this.collapsed)`, i.e. `'true'`/`'false'`, so a saved
  `'false'` round-trips to expanded — consistent with the design's
  "corrupted value → expanded" rule.
- `restoreCollapsed` runs in `connectedCallback`, which fires when the
  panel is appended — before the first `willUpdate` fetch — so a
  restored collapsed state hides the body from the first render.
- Fetching is untouched: `loadHosts`/`requestReport` run regardless of
  `collapsed` (design decision — the API is local and cheap).

### Change 2 — `app/ui/src/features/versions/components/compat-panel.test.ts`

Three edits.

**2a. Extend the imports.** Line 13, add `spyOn` to the bun:test import:

```ts
import {
  afterEach,
  beforeEach,
  describe,
  expect,
  mock,
  spyOn,
  test,
} from 'bun:test';
```

Line 90, destructure the storage key alongside the class:

```ts
const { CompatPanel, COLLAPSED_STORAGE_KEY } = await import('./compat-panel');
```

**2b. Extend the file header comment** (lines 3–10): after
`...the loading/404-reason/error states.` add:

```
// and the collapse toggle (default expanded, body hidden on click,
// persistence across instances, invalid stored value, failed save).
```

**2c. Add a nested describe block** at the end of the file, inside the
top-level `describe('compat-panel', ...)` (after the last test, before
the closing `});` at line 281):

```ts
  describe('compat-panel collapse', () => {
    beforeEach(() => {
      localStorage.removeItem(COLLAPSED_STORAGE_KEY);
    });

    test('is expanded by default', async () => {
      const panel = await mount({});
      await flush();
      expect(panel.shadowRoot!.querySelector('.facets')).not.toBeNull();
      panel.remove();
    });

    test('clicking the chevron hides the body but keeps the header', async () => {
      const panel = await mount({});
      await flush();
      const toggle = panel.shadowRoot!.querySelector('.collapse-toggle')!;
      expect(toggle.getAttribute('aria-expanded')).toBe('true');
      toggle.click();
      await panel.updateComplete;
      expect(panel.shadowRoot!.querySelector('.facets')).toBeNull();
      expect(panel.shadowRoot!.querySelector('.heading')).not.toBeNull();
      expect(panel.shadowRoot!.querySelector('.collapse-toggle')).not.toBeNull();
      expect(toggle.getAttribute('aria-expanded')).toBe('false');
      panel.remove();
    });

    test('persists the collapsed state across panel instances', async () => {
      const first = await mount({});
      await flush();
      first.shadowRoot!.querySelector('.collapse-toggle')!.click();
      await first.updateComplete;
      first.remove();

      const second = await mount({});
      await flush();
      expect(second.shadowRoot!.querySelector('.facets')).toBeNull();
      expect(second.shadowRoot!.querySelector('.heading')).not.toBeNull();
      second.remove();
    });

    test('an invalid stored value keeps the panel expanded', async () => {
      localStorage.setItem(COLLAPSED_STORAGE_KEY, 'garbage');
      const panel = await mount({});
      await flush();
      expect(panel.shadowRoot!.querySelector('.facets')).not.toBeNull();
      panel.remove();
    });

    test('a failed save logs a warning and the toggle still works', async () => {
      const setItem = spyOn(localStorage, 'setItem').mockImplementation(() => {
        throw new Error('quota exceeded');
      });
      const warn = spyOn(console, 'warn');
      const panel = await mount({});
      await flush();
      panel.shadowRoot!.querySelector('.collapse-toggle')!.click();
      await panel.updateComplete;
      expect(panel.shadowRoot!.querySelector('.facets')).toBeNull();
      expect(warn).toHaveBeenCalled();
      setItem.mockRestore();
      warn.mockRestore();
      panel.remove();
    });
  });
```

Notes for the implementer:
- The nested `beforeEach` runs after the outer one, so the storage key
  is cleared for every collapse test regardless of the outer mock
  resets.
- The existing nine tests pass unchanged: with the default expanded
  state, `renderBody` emits exactly what the old render emitted for
  each state branch (spinner, `.error`, `.hint`, badges, `ui-select`,
  `.facets`, `.sdk-range`), and the new header row adds only elements
  those tests do not assert against.
- The page tests in `atlas-page.test.ts` (`describe('compat panel')`,
  3 tests) also pass unchanged: the panel element stays mounted when
  collapsed; those tests assert only presence and the `.version`
  binding.
- `mount()` appends the panel (firing `connectedCallback` → restore)
  and awaits `updateComplete`; `flush()` yields a macrotask so pending
  seam-mock resolutions settle — both helpers already exist in the
  file and are reused as-is.

### Verify

```sh
cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui
bun test src/features/versions/components/compat-panel.test.ts
bun test
bun run build
```

The first new test (`is expanded by default`) is trivially green before
the change; `clicking the chevron hides the body but keeps the header`
fails before it (`.collapse-toggle` does not exist) and passes after —
that is the TDD anchor for this task.

### Commit

```
feat(ui): collapse the compat panel body

Added a collapsed state to compat-panel with a permanent header
row: the title and a chevron toggle button stay visible in every
state branch, while the spinner, error, hints, facets and notes
render only when expanded. The header middle content (tag select,
verdict badge, SDK range) still shows only in the full-report
branch, so the expanded appearance is unchanged. The collapse
state persists in localStorage under atlas-compat-collapsed,
restored on connect with an invalid-value fallback to expanded
and saved best-effort on toggle with a console.warn on failure.
Added collapse tests covering the default, toggle, persistence,
invalid value and failed-save cases.

The panel is a secondary feature that permanently occupied layout
space; users need a way to reclaim it without losing the header
that keeps the panel discoverable.
```

---

## Task 2: i18n — extract and translate the toggle aria-label

**Files:**
- `app/ui/xliff/ru.xlf`
- `app/ui/src/features/localization/generated/locales/ru.ts` (regenerated)

Depends on Task 1 (the `msg('Toggle compatibility panel')` string must
exist in the source).

### Change 1 — extract

From `app/ui` run:

```sh
bun i18n:extract
```

This adds one new `<trans-unit>` to `app/ui/xliff/ru.xlf` (the only
target locale in `lit-localize.json` is `ru`) with
`<source>Toggle compatibility panel</source>` and no `<target>`. The
unit id is generated by the tool — locate the unit by its `<source>`,
not by id.

### Change 2 — fill the Russian target

In `app/ui/xliff/ru.xlf`, in the new unit, directly below the
`<source>` element add:

```xml
<target>Свернуть или развернуть панель совместимости</target>
```

### Change 3 — regenerate the locale module

From `app/ui` run:

```sh
bun run build
```

The `pre-build` hook runs `bun i18n:build`, which regenerates
`src/features/localization/generated/locales/ru.ts` with the new
message. This is the same scope as the previous locale commit
precedent (97c4f74): only the xliff file and the regenerated
`generated/locales/ru.ts` change.

### Verify

```sh
cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui
grep -c 'Свернуть или развернуть панель совместимости' xliff/ru.xlf   # 1
grep -c 'Toggle compatibility panel' xliff/ru.xlf                     # ≥1
bun test
bun run build
```

### Commit

Stage exactly two files:
`app/ui/xliff/ru.xlf` and
`app/ui/src/features/localization/generated/locales/ru.ts`.

```
chore(ui): translate the collapse toggle label

Extracted the new chevron-button aria-label to the xliff files and
filled its Russian target, then rebuilt the generated locale
modules.

The toggle button label must not fall back to English in the
Russian locale, matching the previous locale commit precedent.
```

---

## Task 3: Final verification (no commit)

Depends on Tasks 1–2.

```sh
cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui
bun test                 # full suite green
bun run build            # i18n + tsc + vite green
cd ..
git status --porcelain   # must be empty (both commits landed)
git log --oneline -2     # the two task commits, nothing else
```

If anything is dirty or red, fix it in the owning task's file(s) and amend
that task's commit — never create a fixup commit outside the plan's scope.

---

## Risks spotted in source (for the implementer)

- The old `render()` used early returns per state branch; the new
  structure always renders the header first. The only behavioral
  difference in the expanded state is the added toggle button — every
  existing assertion target (spinner, `.error`, `.hint`, badges,
  `ui-select`, `.facets`, `.sdk-range`) is emitted by `renderBody`
  exactly as before.
- `renderHeaderMiddle` gates on `report === null` rather than
  replicating the old full-report branch's host checks; a non-null
  report implies a non-null `selectedTag` and non-empty `hosts.tags`
  (the report is only fetched after a tag is picked), so the expanded
  header content is identical.
- `spyOn(localStorage, 'setItem', ...)` intercepts the real happy-dom
  storage instance; `mockRestore()` at the end of the failed-save test
  is mandatory or later tests would inherit the throwing setter.
- `bun i18n:extract` may reformat `ru.xlf` beyond the one new unit
  (attribute order, whitespace). Review the diff; only the new unit's
  `<target>` is hand-written, everything else is tool output.
- The `aria-expanded` value is written as the literal strings
  `'true'`/`'false'` (not booleans) so the attribute reflects correctly
  in the DOM, matching the locale-switcher idiom.
