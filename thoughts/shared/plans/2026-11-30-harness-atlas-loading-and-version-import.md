# harness-atlas UI: Centered Loading Spinner + Add Version on Project Page

**Goal:** Replace the projects-page skeleton loading state with a centered
`ui-spinner`, remove the redundant per-card "Import version" button, and add an
"Add version" flow on the atlas page (timeline button → minimal archive-only
import dialog reusing `ProjectsController`).

**Architecture:** Three independent changes. (1) A new shared `ui-spinner`
component (CSS-only rotation, same technique as `ui-button`'s loading state)
used in the projects-page loading branch. (2) Deletion of the card-import
button + `openImportVersion()` from `projects-page.ts`. (3) A dumb
`add-version` event from `version-timeline`, handled by `atlas-page`, which
opens an archive-only `modal-dialog` and drives `ProjectsController.startImport`
with `isNewProject: false`; success reloads versions via `AtlasController.init()`
and activates the freshly imported label.

**Design:** thoughts/shared/designs/2026-11-30-harness-atlas-loading-and-version-import-design.md

**Target repo:** `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui/`
All paths below are relative to that directory. Tests run with `bun test` from
`app/ui/` (no `test` script in package.json — bun's default discovery).

---

## Implementation Decisions (gap-filling)

- **No shared-components barrel exists.** `ui-*` components are imported
  side-effect style where used (`import '@/shared/components/ui-skeleton'`).
  `ui-spinner` follows the same pattern — no barrel to register in.
- **`addDisabled` prop on `version-timeline`.** The design requires disabling
  "Add version" while an import job runs, but the timeline is a dumb view.
  Solution: a `@property({ type: Boolean }) addDisabled = false` prop bound by
  atlas-page to `ProjectsController.importRunning`. Props in, events out —
  preserved.
- **Archive helpers extracted, not duplicated.** `isSupportedArchive()` and
  `formatFileSize()` are module-private in `projects-page.ts` but needed again
  in `atlas-page.ts`. Extracted verbatim to `src/shared/utils/archive.ts`
  (new directory — `shared/` has `components/ services/ types/`, no utils yet).
- **Job-failure surfacing in the minimal dialog.** `startImport()` resolves
  (does not throw) when a *job* fails — projects-page shows the `importJobs`
  rows. The minimal dialog has no job-row list; instead, when
  `importSucceeded` is false, the failed row's `error` is surfaced through the
  same `import-error` paragraph. Pre-flight/start failures still throw and are
  caught normally.
- **New-version activation.** After success: `AtlasController.init()` reloads
  versions (and auto-activates `versions[0]`); the page then diffs the version
  labels captured at dialog-open against the reloaded list and calls
  `setVersion()` on the fresh label. If no new label can be identified
  (re-imported/overwritten label), `init()`'s default activation stands.
- **`openImportVersion()` removal.** The new entry point lives on atlas-page,
  so the projects-page method and its test are removed. The import dialog's
  `importTarget` plumbing (heading ternary, "Importing into" branch,
  `isNewProject` flag) is left intact — it becomes inert (`importTarget` is
  always null) but removing it would churn ~12 state fields and 10+ template
  branches for zero behavior change (design explicitly rejects the big
  refactor).
- **i18n.** All new user-facing strings go through `msg()`. New catalogue
  strings are extracted in the final integration step (`bun run i18n:extract`).

---

## Dependency Graph

```
Batch 1 (parallel): 1.1, 1.2                        [foundation - no deps]
Batch 2 (parallel): 2.1, 2.2                        [2.1: none new; 2.2: depends on 1.1 + 1.2]
Batch 3 (parallel): 3.1                             [depends on 2.1 + 1.2]
Batch 4 (parallel): 4.1                             [integration verification - depends on all]
```

---

## Batch 1: Foundation (parallel — 2 implementers)

### Task 1.1: `ui-spinner` shared component
**File:** `src/shared/components/ui-spinner.ts`
**Test:** `src/shared/components/ui-spinner.test.ts`
**Depends:** none

Test (complete):

```typescript
// shared/components/ui-spinner.test.ts
//
// bun tests for the indeterminate loading spinner. Uses the shared
// happy-dom shim; verifies the spinner element renders and carries
// the accessible label.

import { installDom } from '@/testing/dom';
import { describe, expect, test } from 'bun:test';

// Register the DOM globals before lit and the component are imported.
installDom();

const { UiSpinner } = await import('./ui-spinner');

describe('ui-spinner', () => {
  test('renders a visible spinner element', async () => {
    const spinner = new UiSpinner();
    document.body.appendChild(spinner);
    await spinner.updateComplete;
    expect(spinner.shadowRoot!.querySelector('.spinner')).not.toBeNull();
    spinner.remove();
  });

  test('exposes the accessible label on the status region', async () => {
    const spinner = new UiSpinner();
    spinner.label = 'Loading projects…';
    document.body.appendChild(spinner);
    await spinner.updateComplete;
    const region = spinner.shadowRoot!.querySelector('[role="status"]')!;
    expect(region.getAttribute('aria-label')).toBe('Loading projects…');
    spinner.remove();
  });

  test('defaults to a generic loading label', async () => {
    const spinner = new UiSpinner();
    document.body.appendChild(spinner);
    await spinner.updateComplete;
    expect(
      spinner
        .shadowRoot!.querySelector('[role="status"]')!
        .getAttribute('aria-label')
    ).toBe('Loading');
    spinner.remove();
  });
});
```

Implementation (complete):

```typescript
// app/ui/src/shared/components/ui-spinner.ts
//
// Small indeterminate loading spinner (pure CSS rotation — the same
// technique as ui-button's loading state) for centering inside a
// container while data loads.

import { LitElement, css, html } from 'lit';
import { customElement, property } from 'lit/decorators.js';

@customElement('ui-spinner')
export class UiSpinner extends LitElement {
  /** Accessible name announced by the status region. */
  @property() label = 'Loading';

  render() {
    return html`<div
      class="spinner"
      role="status"
      aria-label=${this.label}
    ></div>`;
  }

  static styles = css`
    :host {
      display: inline-block;
      width: 24px;
      height: 24px;
    }
    .spinner {
      width: 100%;
      height: 100%;
      border: 3px solid var(--theme-color-border);
      border-top-color: var(--theme-color-primary);
      border-radius: 50%;
      animation: spin 0.8s linear infinite;
    }
    @keyframes spin {
      to {
        transform: rotate(360deg);
      }
    }
    @media (prefers-reduced-motion: reduce) {
      .spinner {
        animation-duration: 2s;
      }
    }
  `;
}

declare global {
  interface HTMLElementTagNameMap {
    'ui-spinner': UiSpinner;
  }
}
```

**Verify:** `cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui && bun test src/shared/components/ui-spinner.test.ts`
**Commit:** `feat(harness-atlas-ui): add ui-spinner shared component`

### Task 1.2: Shared archive helpers
**File:** `src/shared/utils/archive.ts` (new directory `src/shared/utils/`)
**Test:** `src/shared/utils/archive.test.ts`
**Depends:** none

Test (complete — pure functions, no DOM shim needed):

```typescript
// shared/utils/archive.test.ts
//
// bun tests for the archive-import helpers shared by the projects
// page and the atlas page dialogs.

import { describe, expect, test } from 'bun:test';
import { formatFileSize, isSupportedArchive } from './archive';

describe('isSupportedArchive', () => {
  test('accepts .zip and .tar.gz in any casing', () => {
    expect(isSupportedArchive('plugin.zip')).toBe(true);
    expect(isSupportedArchive('plugin.tar.gz')).toBe(true);
    expect(isSupportedArchive('PLUGIN.ZIP')).toBe(true);
    expect(isSupportedArchive('my.plugin.TAR.GZ')).toBe(true);
  });

  test('rejects anything the backend importer does not accept', () => {
    expect(isSupportedArchive('plugin.tar')).toBe(false);
    expect(isSupportedArchive('plugin.gz')).toBe(false);
    expect(isSupportedArchive('plugin')).toBe(false);
    expect(isSupportedArchive('')).toBe(false);
  });
});

describe('formatFileSize', () => {
  test('formats bytes without scaling', () => {
    expect(formatFileSize(0)).toBe('0 B');
    expect(formatFileSize(512)).toBe('512 B');
    expect(formatFileSize(1023)).toBe('1023 B');
  });

  test('scales to KB/MB and stops at GB', () => {
    expect(formatFileSize(1024)).toBe('1.0 KB');
    expect(formatFileSize(1536 * 1024)).toBe('1.5 MB');
    // Anything ≥ GB range clamps at the last unit.
    expect(formatFileSize(3 * 1024 ** 4)).toBe('3.0 GB');
  });
});
```

Implementation (complete — moved verbatim from `projects-page.ts`):

```typescript
// app/ui/src/shared/utils/archive.ts
//
// Pure helpers for the archive-import dialogs (projects page and
// atlas page): extension validation against the formats the backend
// importer accepts (app/src/importer/archive.rs — zip and tar.gz
// only) and human-readable file sizes.

/** The archive extensions the backend importer actually accepts. */
export function isSupportedArchive(name: string): boolean {
  return /\.(zip|tar\.gz)$/i.test(name);
}

/** Human-readable size for the selected-archive line ("1.2 MB"). */
export function formatFileSize(bytes: number): string {
  if (bytes < 1024) return `${bytes} B`;
  const units = ['KB', 'MB', 'GB'];
  let value = bytes;
  let unit = -1;
  do {
    value /= 1024;
    unit += 1;
  } while (value >= 1024 && unit < units.length - 1);
  return `${value.toFixed(1)} ${units[unit]}`;
}
```

**Verify:** `cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui && bun test src/shared/utils/archive.test.ts`
**Commit:** `feat(harness-atlas-ui): extract shared archive import helpers`

---

## Batch 2: Core changes (parallel — 2 implementers)

### Task 2.1: `version-timeline` — Add version button + `add-version` event
**File:** `src/features/versions/components/version-timeline.ts`
**Also touched (one-line barrel export):** `src/features/versions/index.ts`
**Test:** `src/features/versions/components/version-timeline.test.ts`
**Depends:** none (uses existing `ui-button`)

**Edit 1 — imports** (after the existing `ui-icon` import, line ~13):

```typescript
import '@/shared/components/ui-button';
```

**Edit 2 — event type** (after `VersionSelectedEvent`, line ~15):

```typescript
/** Fired when the user asks to add a version (no detail). */
export type AddVersionEvent = CustomEvent<void>;
```

**Edit 3 — new prop** (after `activeVersion`, line ~41):

```typescript
  /** True while a version-import job runs on the page — disables the
      Add version affordance (the page owns the import state; this
      view stays dumb). */
  @property({ type: Boolean }) addDisabled = false;
```

**Edit 4 — render()** — replace the whole `render()` method (lines ~82–101) with:

```typescript
  render() {
    if (this.versions.length === 0) {
      return html`
        <div class="wrap">
          <span class="none">${msg('No versions imported yet.')}</span>
          ${this.renderAddButton()}
        </div>
      `;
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
        ${this.renderAddButton()}
      </div>
    `;
  }

  /** The Add version affordance. Fixed at the end of `.wrap` —
      OUTSIDE the scrolling `.track` and without the `chip` class, so
      it never participates in `_updateOverflow()` /
      `_scrollActiveChipIntoView()`. */
  private renderAddButton() {
    return html`
      <ui-button
        class="add-version"
        variant="ghost"
        size="sm"
        icon="plus"
        label=${msg('Add version')}
        ?disabled=${this.addDisabled}
        @click=${() => this.emitAddVersion()}
      ></ui-button>
    `;
  }
```

**Edit 5 — emit method** (next to `emitSelect`, line ~155):

```typescript
  /** Ask the page to open the add-version import flow. */
  private emitAddVersion(): void {
    this.dispatchEvent(
      new CustomEvent('add-version', {
        bubbles: true,
        composed: true,
      }) as AddVersionEvent
    );
  }
```

**Edit 6 — styles** (inside `static styles`, after the `.none` rule, line ~402):

```css
    .add-version {
      flex: none;
    }
```

**Edit 7 — barrel** — `src/features/versions/index.ts` becomes:

```typescript
// app/ui/src/features/versions/index.ts
// Public surface of the versions feature.

export { VersionTimeline } from './components/version-timeline';
export type {
  AddVersionEvent,
  VersionSelectedEvent,
} from './components/version-timeline';
```

**Test edits** — `src/features/versions/components/version-timeline.test.ts`:

`ui-button` is now rendered inside the timeline's shadow tree and it is
form-associated; happy-dom lacks `ElementInternals`. Add the shim right after
`installDom();` (line ~15), before the dynamic import:

```typescript
// happy-dom (21.x) does not implement ElementInternals; ui-button is
// form-associated and only reads `.form` (always null outside a form).
if (typeof HTMLElement.prototype.attachInternals !== 'function') {
  (HTMLElement.prototype as unknown as Record<string, unknown>).attachInternals =
    function () {
      return { form: null };
    };
}
```

Add these tests inside the existing `describe('version-timeline', ...)`:

```typescript
  test('the add-version button renders in the populated and empty states', async () => {
    const populated = await makeTimeline();
    expect(
      populated.shadowRoot!.querySelector('ui-button.add-version')
    ).not.toBeNull();
    populated.remove();

    const empty = await makeTimeline([]);
    expect(
      empty.shadowRoot!.querySelector('ui-button.add-version')
    ).not.toBeNull();
    // Still no scroll arrows in the empty state.
    expect(empty.shadowRoot!.querySelector('.scroll-arrow')).toBeNull();
    empty.remove();
  });

  test('clicking add-version emits a bubbling, composed add-version event', async () => {
    const timeline = await makeTimeline();
    const events: CustomEvent[] = [];
    timeline.addEventListener('add-version', (e) =>
      events.push(e as CustomEvent)
    );
    // ui-button is form-associated: click its inner button (clicking
    // the host would not reach the internal listener).
    timeline
      .shadowRoot!.querySelector('ui-button.add-version')!
      .shadowRoot!.querySelector('button')!
      .click();
    expect(events).toHaveLength(1);
    expect(events[0].bubbles).toBe(true);
    expect(events[0].composed).toBe(true);
    timeline.remove();
  });

  test('addDisabled disables the add-version button', async () => {
    const timeline = await makeTimeline();
    const host = timeline.shadowRoot!.querySelector('ui-button.add-version')!;
    expect(host.hasAttribute('disabled')).toBe(false);

    timeline.addDisabled = true;
    await timeline.updateComplete;
    expect(host.hasAttribute('disabled')).toBe(true);
    timeline.remove();
  });

  test('the add-version button sits outside the scrolling track', async () => {
    const timeline = await makeTimeline();
    const button = timeline.shadowRoot!.querySelector('.add-version')!;
    expect(button.closest('.track')).toBeNull();
    expect(button.closest('.wrap')).not.toBeNull();
    timeline.remove();
  });
```

**Verify:** `cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui && bun test src/features/versions/components/version-timeline.test.ts`
**Commit:** `feat(harness-atlas-ui): add add-version affordance to version-timeline`

### Task 2.2: `projects-page` — centered spinner + drop card-import button
**File:** `src/pages/projects-page.ts`
**Test:** `src/pages/projects-page.test.ts`
**Depends:** 1.1 (ui-spinner), 1.2 (archive utils)

**Edit 1 — header comment** (lines 1–9): replace the last sentence
(`"Import version" on a project card reuses the dialog without the creation
step.`) with:

```
// Adding a version to an existing project lives on the atlas page
// (version timeline), not on the cards here.
```

**Edit 2 — imports:** replace the `ui-skeleton` side-effect import (line ~34):

```typescript
import '@/shared/components/ui-spinner';
```

and add the archive-utils import next to the other `@/shared/...` imports:

```typescript
import { formatFileSize, isSupportedArchive } from '@/shared/utils/archive';
```

**Edit 3 — delete the local helper functions** `isSupportedArchive`
(lines ~44–47) and `formatFileSize` (lines ~49–60) including their comments —
they now come from `@/shared/utils/archive`.

**Edit 4 — delete `openImportVersion()`** (lines ~144–150, method + its doc
comment). Nothing else references it after Edit 6.

**Edit 5 — loading branch** in `renderBody()` (lines ~506–513). Replace:

```typescript
    if (loading) {
      return html`
        <div class="cards">
          <ui-skeleton lines="4" height="120px"></ui-skeleton>
          <ui-skeleton lines="4" height="120px"></ui-skeleton>
        </div>
      `;
    }
```

with:

```typescript
    if (loading) {
      return html`
        <div class="loading">
          <ui-spinner label=${msg('Loading projects…')}></ui-spinner>
        </div>
      `;
    }
```

**Edit 6 — remove the card-import button** from the card markup (lines ~549–558).
Delete this block exactly:

```typescript
                <ui-button
                  class="card-import"
                  variant="ghost"
                  size="sm"
                  icon="upload"
                  label=${msg('Import version')}
                  @click=${(e: MouseEvent) => {
                    e.stopPropagation();
                    this.openImportVersion(project);
                  }}
                ></ui-button>
```

The `card-delete` button and its `e.stopPropagation()` guard stay.

**Edit 7 — styles:** add after the `.cards` rule (line ~200):

```css
    /* Loading state: one centered spinner instead of skeleton cards. */
    .loading {
      display: flex;
      align-items: center;
      justify-content: center;
      padding: var(--theme-space-8, 48px) 0;
    }
```

**Test edits** — `src/pages/projects-page.test.ts`:

**T1 — make the project list mock controllable.** Add module-level knobs next
to the other `let` fixtures (after line ~48):

```typescript
let listProjectsResult: ProjectView[] = [];
let holdListProjects = false;
let releaseListProjects: ((projects: ProjectView[]) => void) | null = null;
```

In the `mock.module('@/shared/services/atlas-api', ...)` factory, replace
`listProjects: () => Promise.resolve([]),` (line ~61) with:

```typescript
  listProjects: () => {
    if (holdListProjects) {
      return new Promise<ProjectView[]>((resolve) => {
        releaseListProjects = resolve;
      });
    }
    return Promise.resolve(listProjectsResult);
  },
```

**T2 — delete the obsolete test** `'Import version" opens the dialog without
the creation step'` (lines ~877–905) — the method it drives no longer exists.

**T3 — add the new tests** (inside the existing top-level `describe`):

```typescript
  test('the loading branch renders a centered ui-spinner, not skeletons', async () => {
    holdListProjects = true;
    const page = new ProjectsPage();
    document.body.appendChild(page);
    await page.updateComplete;

    expect(page.shadowRoot!.querySelector('ui-spinner')).not.toBeNull();
    expect(page.shadowRoot!.querySelector('ui-skeleton')).toBeNull();
    expect(page.shadowRoot!.querySelector('.cards')).toBeNull();

    holdListProjects = false;
    releaseListProjects!([]);
    await settle(page);
    expect(page.shadowRoot!.querySelector('ui-spinner')).toBeNull();
    page.remove();
  });

  test('project cards no longer offer "Import version"', async () => {
    listProjectsResult = [project('demo')];
    const page = new ProjectsPage();
    document.body.appendChild(page);
    await page.updateComplete;
    await settle(page);

    const card = page.shadowRoot!.querySelector('.card')!;
    expect(card).not.toBeNull();
    expect(card.querySelector('ui-button.card-import')).toBeNull();
    // Delete stays.
    expect(card.querySelector('ui-button.card-delete')).not.toBeNull();

    listProjectsResult = [];
    page.remove();
  });
```

**Verify:** `cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui && bun test src/pages/projects-page.test.ts && bun test src/pages/projects.controller.test.ts`
**Commit:** `feat(harness-atlas-ui): centered loading spinner, drop per-card import button`

---

## Batch 3: Atlas page integration (1 implementer)

### Task 3.1: `atlas-page` — add-version dialog driven by `ProjectsController`
**File:** `src/pages/atlas-page.ts`
**Test:** `src/pages/atlas-page.test.ts`
**Depends:** 2.1 (`add-version` event, `addDisabled` prop), 1.2 (archive utils)

**Edit 1 — imports** (after the existing `@/shared/components/...` imports,
lines ~12–15):

```typescript
import { ProjectsController } from './projects.controller';
import { formatFileSize, isSupportedArchive } from '@/shared/utils/archive';
import '@/shared/components/ui-button';
import '@/shared/components/ui-icon';
import '@/shared/components/form-field';
```

**Edit 2 — controller + state** (after the `colourPickBlockId` state, line ~48):

```typescript
  /** Import orchestration for "Add version": reuses the projects-page
      controller (job tracking via SSE + polling fallback). Its
      trailing projects-list refresh inside startImport is harmless
      here — one extra listProjects call. */
  private readonly imports = new ProjectsController(this);

  // Add-version dialog state: an archive-only import into the open
  // project (no git tab, no project name, no mode switch).
  @state() private versionImportOpen = false;
  @state() private versionArchiveFile: File | null = null;
  @state() private versionArchiveLabel = '';
  /** True while a dragged file hovers over the archive drop zone. */
  @state() private versionDragOver = false;
  @state() private versionImportError = '';
  @state() private versionImporting = false;
  /** Version labels present when the import started, so the freshly
      imported version can be identified after the reload. */
  private versionLabelsBeforeImport = new Set<string>();
```

**Edit 3 — timeline wiring** in `render()` (lines ~304–310). Replace:

```typescript
          <version-timeline
            .versions=${state.versions}
            .activeVersion=${state.activeVersion}
            @version-selected=${this.onVersionSelected}
          ></version-timeline>
```

with:

```typescript
          <version-timeline
            .versions=${state.versions}
            .activeVersion=${state.activeVersion}
            ?addDisabled=${this.imports.importRunning}
            @version-selected=${this.onVersionSelected}
            @add-version=${this.onAddVersion}
          ></version-timeline>
```

**Edit 4 — dialog markup.** Insert a second `modal-dialog` right after the
existing block-colour `modal-dialog` (after line ~337, still inside the
`render()` return):

```html
      <modal-dialog
        heading=${msg('Add version')}
        style="--modal-max-width: 560px"
        ?open=${this.versionImportOpen}
        ?busy=${this.versionImporting}
        @modal-close=${() => this.closeVersionImport()}
      >
        <p class="import-target">
          ${msg('Importing into')} <strong>${this.projectId}</strong>
        </p>
        <label class="file-label" for="version-import-file">
          ${msg('Archive file')}
        </label>
        <input
          id="version-import-file"
          class="file-input"
          type="file"
          accept=".zip,.tar.gz"
          @change=${(e: Event) => {
            this.setVersionArchiveFile(
              (e.target as HTMLInputElement).files?.[0] ?? null
            );
          }}
        />
        <div
          class="drop-zone ${this.versionArchiveFile !== null
            ? 'has-file'
            : ''} ${this.versionDragOver ? 'dragover' : ''}"
          role="button"
          tabindex="0"
          aria-label=${msg('Choose archive file or drop it here')}
          @click=${() => this.versionFileInput?.click()}
          @keydown=${(e: KeyboardEvent) => {
            if (e.key === 'Enter' || e.key === ' ') {
              e.preventDefault();
              this.versionFileInput?.click();
            }
          }}
          @dragover=${(e: DragEvent) => this.onVersionDragOver(e)}
          @dragleave=${(e: DragEvent) => this.onVersionDragLeave(e)}
          @drop=${(e: DragEvent) => this.onVersionDrop(e)}
        >
          ${this.versionArchiveFile === null
            ? html`
                <ui-icon class="drop-icon" name="upload" size="24"></ui-icon>
                <span class="drop-text">
                  ${msg('Choose archive file or drop it here')}
                </span>
              `
            : html`
                <ui-icon class="drop-icon" name="package" size="20"></ui-icon>
                <span class="drop-text">
                  <span class="file-name">${this.versionArchiveFile.name}</span>
                  <span class="file-size">
                    · ${formatFileSize(this.versionArchiveFile.size)}
                  </span>
                </span>
                <ui-button
                  variant="ghost"
                  size="sm"
                  icon="x"
                  label=${msg('Clear selected file')}
                  @click=${(e: MouseEvent) => {
                    e.stopPropagation();
                    this.clearVersionArchiveFile();
                  }}
                ></ui-button>
              `}
        </div>
        <p class="file-hint">${msg('Supported formats: .zip, .tar.gz')}</p>
        <form-field
          label=${msg('Version label (optional)')}
          fieldId="version-import-label"
          .value=${this.versionArchiveLabel}
          placeholder=${msg('e.g. v0.1.0 — defaults to the file name')}
          @input=${(e: InputEvent) => {
            this.versionArchiveLabel = (e.target as HTMLInputElement).value;
          }}
        ></form-field>
        ${this.versionImportError === ''
          ? ''
          : html`<p class="import-error">${this.versionImportError}</p>`}
        <ui-button slot="footer" @click=${() => this.closeVersionImport()}>
          ${msg('Cancel')}
        </ui-button>
        <ui-button
          slot="footer"
          variant="primary"
          ?loading=${this.versionImporting}
          @click=${() => void this.submitVersionImport()}
        >
          ${msg('Start import')}
        </ui-button>
      </modal-dialog>
```

**Edit 5 — methods** (add after `onVersionSelected`, line ~386):

```typescript
  // -- Add version (archive import into the open project) -------------

  /** The hidden file input behind the drop zone. */
  private get versionFileInput(): HTMLInputElement | null {
    return this.renderRoot.querySelector<HTMLInputElement>(
      '#version-import-file'
    );
  }

  /** Shared picker/drop intake: only the formats the backend importer
   * supports are accepted; anything else lands in the dialog's error
   * channel. A rejected file keeps the current selection. */
  private setVersionArchiveFile(file: File | null): void {
    if (file !== null && !isSupportedArchive(file.name)) {
      this.versionImportError = msg(
        'Unsupported archive format (expected .zip or .tar.gz).'
      );
      return;
    }
    this.versionImportError = '';
    this.versionArchiveFile = file;
  }

  /** Reset the picked archive; the hidden input's value is cleared too
   * so choosing the same file again still fires a change event. */
  private clearVersionArchiveFile(): void {
    this.versionArchiveFile = null;
    this.versionImportError = '';
    const input = this.versionFileInput;
    if (input !== null) input.value = '';
  }

  private onVersionDragOver(e: DragEvent): void {
    e.preventDefault();
    this.versionDragOver = true;
  }

  private onVersionDragLeave(e: DragEvent): void {
    // Moving between the zone's children fires dragleave as well; only
    // drop the highlight when the pointer actually left the zone.
    const zone = e.currentTarget;
    if (
      zone instanceof Element &&
      e.relatedTarget instanceof Node &&
      zone.contains(e.relatedTarget)
    ) {
      return;
    }
    this.versionDragOver = false;
  }

  private onVersionDrop(e: DragEvent): void {
    e.preventDefault();
    this.versionDragOver = false;
    this.setVersionArchiveFile(e.dataTransfer?.files[0] ?? null);
  }

  private readonly onAddVersion = (): void => {
    // Snapshot the known labels so the freshly imported version can be
    // identified after the reload.
    this.versionLabelsBeforeImport = new Set(
      this.controller.versions.map((v) => v.label)
    );
    this.versionArchiveFile = null;
    this.versionArchiveLabel = '';
    this.versionImportError = '';
    this.imports.dismissImport();
    this.versionImportOpen = true;
  };

  private closeVersionImport(): void {
    this.versionImportOpen = false;
    this.imports.dismissImport();
  }

  private async submitVersionImport(): Promise<void> {
    this.versionImportError = '';
    if (this.versionArchiveFile === null) {
      this.versionImportError = msg('Choose an archive file.');
      return;
    }
    this.versionImporting = true;
    try {
      await this.imports.startImport({
        project: this.projectId,
        isNewProject: false,
        archive: {
          file: this.versionArchiveFile,
          label:
            this.versionArchiveLabel.trim() === ''
              ? null
              : this.versionArchiveLabel.trim(),
        },
      });
      if (this.imports.importSucceeded) {
        this.versionImportOpen = false;
        this.imports.dismissImport();
        // Reload versions, then activate the freshly imported one.
        // init() already activates versions[0]; the explicit setVersion
        // only fires when a new label can be identified (a re-imported
        // label keeps init()'s default activation).
        await this.controller.init(this.projectId);
        const fresh = this.controller.versions.find(
          (v) => !this.versionLabelsBeforeImport.has(v.label)
        );
        if (fresh) await this.controller.setVersion(fresh.label);
      } else {
        // Job failure: startImport resolves without throwing. Surface
        // the failed row's error inline and keep the dialog open for
        // retry (a 409 cannot occur: isNewProject is false).
        const failed = this.imports.importJobs.find(
          (row) => row.status === 'failed'
        );
        this.versionImportError =
          failed?.error ?? msg('The import failed. Please try again.');
      }
    } catch (err) {
      this.versionImportError =
        err instanceof Error ? err.message : String(err);
    } finally {
      this.versionImporting = false;
    }
  }
```

**Edit 6 — styles** (add at the end of `static styles`, before the closing
backtick, after the `outliner-panel, inspector-panel` rule):

```css
    /* Add-version import dialog (archive-only): mirrors the projects
       page dialog's drop-zone look. */
    .import-target {
      margin: 0 0 var(--theme-space-2, 8px);
      color: var(--theme-color-text-secondary, var(--theme-color-text-primary));
    }
    .file-label {
      display: block;
      margin: var(--theme-space-2, 8px) 0 4px;
      font-size: 0.9rem;
      color: var(--theme-color-text-primary);
    }
    .file-input {
      display: none;
    }
    .drop-zone {
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      gap: var(--theme-space-2, 8px);
      margin-bottom: 4px;
      padding: var(--theme-space-5, 16px) var(--theme-space-4, 12px);
      background: var(--theme-color-surface-sunken);
      border: 1px solid var(--theme-color-border);
      border-radius: var(--theme-radius-md, 8px);
      cursor: pointer;
      text-align: center;
      transition:
        border-color var(--theme-duration) var(--theme-ease),
        box-shadow var(--theme-duration) var(--theme-ease),
        background-color var(--theme-duration) var(--theme-ease);
    }
    .drop-zone:hover {
      border-color: var(--theme-color-border-strong);
    }
    .drop-zone:focus-visible {
      outline: none;
      border-color: var(--theme-color-primary);
      box-shadow: var(--theme-focus-ring);
    }
    .drop-zone.dragover {
      border-color: var(--theme-color-primary);
      background: var(--theme-color-primary-soft);
    }
    .drop-zone.has-file {
      flex-direction: row;
      justify-content: flex-start;
      text-align: left;
    }
    .drop-icon {
      color: var(--theme-color-text-muted);
    }
    .drop-zone:hover .drop-icon,
    .drop-zone.dragover .drop-icon {
      color: var(--theme-color-primary);
    }
    .drop-text {
      display: flex;
      align-items: baseline;
      gap: 4px;
      min-width: 0;
      max-width: 100%;
      font-size: 0.9rem;
      color: var(--theme-color-text-secondary, var(--theme-color-text-primary));
    }
    .has-file .drop-text {
      flex: 1;
    }
    .file-name {
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      font-weight: 500;
      color: var(--theme-color-text-primary);
    }
    .file-size {
      flex: none;
      color: var(--theme-color-text-muted);
    }
    .file-hint {
      margin: 0 0 var(--theme-space-2, 8px);
      font-size: 0.8rem;
      color: var(--theme-color-text-secondary, var(--theme-color-text-primary));
    }
    .import-error {
      margin: var(--theme-space-2, 8px) 0 0;
      color: var(--theme-color-danger, #b3261e);
    }
```

**Test edits** — `src/pages/atlas-page.test.ts`:

**T1 — extend the atlas-api mock** (the `ProjectsController` default deps now
resolve through this seam). Add module-level knobs after the `emptyColours`
fixture (line ~57):

```typescript
let importArchiveCalls = 0;
let jobEvents: Array<{ status: string; label?: string; error?: string | null }> =
  [];
let versionList: VersionView[] = versions;
```

Inside the `mock.module('@/shared/services/atlas-api', ...)` factory add
(missing entries would be `undefined` and blow up on call):

```typescript
  importArchive: () => {
    importArchiveCalls += 1;
    // Simulate the backend: the import adds a version.
    versionList = [
      ...versionList,
      { label: 'v0.2.0', source: 'archive', createdAt: '2024-01-02' },
    ];
    return Promise.resolve({ jobId: 'job-version-1' });
  },
  importGit: () => Promise.reject(new Error('not mocked')),
  listGitRefs: () => Promise.reject(new Error('not mocked')),
  getJob: () => Promise.reject(new Error('not mocked')),
  subscribeJobEvents: (
    _jobId: string,
    onUpdate: (view: unknown) => void,
    _onError: (error: Error) => void
  ) => {
    for (const view of jobEvents) onUpdate(view);
    return () => {};
  },
```

and change `listVersions: () => Promise.resolve(versions),` to
`listVersions: () => Promise.resolve(versionList),`.

**T2 — helper** to open the dialog through the timeline event (add after
`makePage`):

```typescript
async function openVersionImport(
  page: InstanceType<typeof AtlasPage>
): Promise<HTMLElement> {
  page
    .shadowRoot!.querySelector('version-timeline')!
    .dispatchEvent(
      new CustomEvent('add-version', { bubbles: true, composed: true })
    );
  await page.updateComplete;
  const dialog = [...page.shadowRoot!.querySelectorAll('modal-dialog')].find(
    (m) => (m as HTMLElement & { open: boolean }).open
  )!;
  expect(dialog).toBeDefined();
  return dialog;
}

async function pickArchive(
  page: InstanceType<typeof AtlasPage>
): Promise<void> {
  const input = page.shadowRoot!.querySelector<HTMLInputElement>(
    '#version-import-file'
  )!;
  Object.defineProperty(input, 'files', {
    value: [new File(['x'], 'plugin.zip')],
    configurable: true,
  });
  input.dispatchEvent(new Event('change'));
  await page.updateComplete;
}

function startButton(dialog: HTMLElement): HTMLButtonElement {
  const primary = dialog.querySelectorAll('ui-button[slot="footer"]')[1]!;
  return primary.shadowRoot!.querySelector('button')!;
}
```

**T3 — new describe block:**

```typescript
describe('atlas-page add version', () => {
  test('the add-version event opens the archive-only import dialog', async () => {
    const page = await makePage();
    const dialog = await openVersionImport(page);
    // Archive-only: no git/archive mode switch, target is the open project.
    expect(dialog.querySelectorAll('.mode-tab')).toHaveLength(0);
    expect(dialog.textContent).toContain('proj');
    expect(dialog.textContent).toContain('Archive file');
    page.remove();
  });

  test('submitting starts an archive import and activates the new version', async () => {
    jobEvents = [{ status: 'succeeded', label: 'v0.2.0' }];
    const page = await makePage();
    const dialog = await openVersionImport(page);
    await pickArchive(page);

    startButton(dialog).click();
    await settle(page);

    expect(importArchiveCalls).toBe(1);
    // Dialog closed on success.
    const openDialogs = [
      ...page.shadowRoot!.querySelectorAll('modal-dialog'),
    ].filter((m) => (m as HTMLElement & { open: boolean }).open);
    expect(openDialogs).toHaveLength(0);
    // The freshly imported version is active on the reloaded timeline.
    const timeline = page.shadowRoot!.querySelector('version-timeline')!;
    expect((timeline as unknown as { activeVersion: string }).activeVersion).toBe(
      'v0.2.0'
    );
    page.remove();
  });

  test('a failed import keeps the dialog open and shows the error', async () => {
    jobEvents = [{ status: 'failed', error: 'extraction failed' }];
    const page = await makePage();
    const dialog = await openVersionImport(page);
    await pickArchive(page);

    startButton(dialog).click();
    await settle(page);

    const stillOpen = [
      ...page.shadowRoot!.querySelectorAll('modal-dialog'),
    ].find((m) => (m as HTMLElement & { open: boolean }).open);
    expect(stillOpen).toBeDefined();
    expect(stillOpen!.textContent).toContain('extraction failed');
    page.remove();
  });

  test('submitting without a file shows the inline error', async () => {
    const page = await makePage();
    const dialog = await openVersionImport(page);
    startButton(dialog).click();
    await page.updateComplete;
    expect(dialog.textContent).toContain('Choose an archive file.');
    page.remove();
  });

  test('the timeline add-version affordance is disabled while a job runs', async () => {
    const page = await makePage();
    const timeline = page.shadowRoot!.querySelector('version-timeline')! as unknown as {
      addDisabled: boolean;
    };
    expect(timeline.addDisabled).toBe(false);

    (page as unknown as { imports: { importRunning: boolean } }).imports.importRunning = true;
    page.requestUpdate();
    await page.updateComplete;
    expect(timeline.addDisabled).toBe(true);
    page.remove();
  });
});
```

**Verify:** `cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui && bun test src/pages/atlas-page.test.ts && bun test src/pages/atlas.controller.test.ts`
**Commit:** `feat(harness-atlas-ui): add-version import dialog on the atlas page`

---

## Batch 4: Integration verification (1 implementer)

### Task 4.1: Full suite + typecheck + i18n extraction
**Files:** none created (may touch `xliff/*.xlf` via extraction)
**Depends:** 1.1, 1.2, 2.1, 2.2, 3.1

Run from `collection/project-stack-collection/stacks/tools/harness-atlas/app/ui`:

```sh
bun test                      # full suite — nothing may regress
bun run pre-build             # i18n:build + tsc typecheck
bun run i18n:extract          # pull the new msg() strings into xliff
```

Expected: all existing tests pass unchanged except the ones this plan
explicitly edits; `tsc` reports no errors; the xliff catalogues gain the new
strings (`Loading projects…`, `Add version`, `Importing into`, `Archive file`,
`Choose archive file or drop it here`, `Supported formats: .zip, .tar.gz`,
`Version label (optional)`, `Clear selected file`, `Start import`, `Cancel`,
`Choose an archive file.`, `Unsupported archive format (expected .zip or
.tar.gz).`, `The import failed. Please try again.`).

If `bun run i18n:extract` produces diffs, commit them with:
`chore(harness-atlas-ui): extract new import-dialog strings`

---

## Notes for implementers

- **Do not** give the add-version button the `chip` class or place it inside
  `.track` — it must stay outside the overflow/scroll logic.
- **Do not** modify `ProjectsController` — its trailing `init()` inside
  `startImport` is accepted as-is (design decision).
- The `attachInternals` shim is already present in `projects-page.test.ts` and
  `atlas-page.test.ts`; it must be **added** to `version-timeline.test.ts`
  (Task 2.1) because `ui-button` starts rendering there.
- `version-timeline.test.ts` clicks `ui-button` via
  `host.shadowRoot.querySelector('button').click()` — clicking the host
  element does not reach the internal listener (same pattern as
  `projects-page.test.ts`'s `headerButton` helper).
- All edits to `projects-page.ts` / `atlas-page.ts` are anchored to exact
  existing code blocks shown above; if a block does not match, re-read the
  file and adapt the anchor rather than guessing.
