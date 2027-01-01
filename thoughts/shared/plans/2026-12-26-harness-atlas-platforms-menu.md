# harness-atlas: Projects/Platforms menu (velora-style) + host→platform UI rename — Implementation Plan

**Goal:** Split the harness-atlas home page into two menu sections ("Projects" / "Platforms") using velora's dashboard-layout/sidebar/drawer pattern, and rename "host" to "platform" in all UI strings.

**Architecture:** `projects-page.ts` becomes a thin wrapper (header actions + all dialogs + the `ProjectsController` owner) rendering a new `<projects-layout>` that owns menu/drawer state and renders `<projects-sidebar>` (dumb nav) + `<projects-grid>` (dumb card grid, one per section). The controller gets computed `pluginProjects` / `hostProjects` getters; the `ProjectsDeps` seam is untouched. All "host" wording in UI strings becomes "platform"; internal `'host'` flavor value, `hostProject` field and `getCompatHosts` API names stay.

**Design:** `thoughts/shared/designs/2026-12-26-harness-atlas-platforms-menu-design.md`

---

## Key implementation decisions (gap-fills)

1. **Test framework is bun:test, NOT vitest.** The design says "mirror velora's test suites", but harness-atlas tests use `bun:test` + `installDom()` from `@/testing/dom` + `mock.module` (see `projects-page.test.ts`). The velora `vi.hoisted` localStorage polyfill is a vitest mechanism and does not apply. New tests follow harness-atlas conventions: `installDom()` before Lit imports, `await import()` of the component after `mock.module`, and the `attachInternals` polyfill when `ui-button`/`ui-select` are loaded. `msg()` works without `localizationService.init()` (returns the source string), so no localization preamble is needed — matching existing harness-atlas tests.
2. **Controller ownership stays in `projects-page`.** The page hosts all dialogs (settings/defaults/delete/import) which need controller state, and the layout needs the filtered lists. One controller instance lives in the page; the layout receives plain data properties (`loading`, `error`, `pluginProjects`, `hostProjects`) and dispatches `add-project` / `retry` / `card-settings` / `card-delete` (bubbling + composed) events back up. This avoids double-fetching and keeps the page thin.
3. **Mobile drawer offsets: toolbar `top: 55px`, drawer `top: 107px`.** harness-atlas `app-component` header = 12px top + 12px bottom padding + 30px brand SVG + 1px border ≈ 55px; toolbar height 52px → drawer at 55 + 52 = 107px. The header height is width-independent (no responsive header rules), so the ≤640px refinement block keeps the same numbers (mechanism retained per design; values documented in CSS comments). `app-component` HAS `_applyScale` setting `--full-vh` on `document.documentElement` (only < 390px), so `var(--full-vh, 100vh)` works.
4. **No period filter/sheet anywhere.** Mobile toolbar = burger only.
5. **`_activeSection` is not persisted** (velora doesn't persist either).

---

## Dependency Graph

```
Batch 1 (parallel): 1.1, 1.2, 1.3, 1.4   [controller getters + 3 styles files - no deps]
Batch 2 (parallel): 2.1, 2.2             [sidebar + grid components - depend on batch 1 styles]
Batch 3 (parallel): 3.1, 3.2, 3.3, 3.4   [layout, page rewrite, compat-panel rename, import-dialog rename]
Batch 4 (parallel): 4.1, 4.2, 4.3, 4.4, 4.5, 4.6   [i18n regen + all test files]
Batch 5:             5.1                 [full verification - depends on everything]
```

All `bun` commands run from `/home/archuser/projects/home-repo/collection/project-stack-collection/stacks/tools/harness-atlas/app/ui`.

---

## Batch 1: Foundation (parallel — 4 implementers)

### Task 1.1: Controller flavor getters
**File:** `app/ui/src/pages/projects.controller.ts` (EDIT — insert only; nothing else changes)
**Test:** added in Task 4.5
**Depends:** none

Insert immediately after the `importSucceeded` getter (after the line `}` that closes it, currently line 437):

```typescript
  /** Projects using the plugin pipeline — the "Projects" section list. */
  get pluginProjects(): ProjectView[] {
    return this.projects.filter((project) => project.flavor === 'plugin');
  }

  /** Projects using the host pipeline — the "Platforms" section list. */
  get hostProjects(): ProjectView[] {
    return this.projects.filter((project) => project.flavor === 'host');
  }
```

Do NOT touch `ProjectsDeps`, `defaultDeps()`, or any other member.

**Verify:** `bun test src/pages/projects.controller.test.ts` (all existing tests still pass; getters are additive)
**Commit:** `feat(projects): add pluginProjects/hostProjects flavor getters to ProjectsController`

### Task 1.2: Layout styles
**File:** `app/ui/src/pages/projects/projects-layout.styles.ts` (NEW)
**Test:** none (styles file)
**Depends:** none

```typescript
// app/ui/src/pages/projects/projects-layout.styles.ts
//
// Styles for the projects menu layout: a desktop sidebar + content
// flex row, and a mobile (≤768px) sticky toolbar with an off-canvas
// drawer, mirroring velora's dashboard-layout mechanism.
//
// Offsets are derived from the app-component header height:
// 12px + 12px padding + 30px brand svg + 1px border ≈ 55px, plus the
// 52px toolbar → drawer top 107px. The header height does not change
// with viewport width, so the ≤640px refinement keeps the same values
// (the breakpoint block is kept so the mechanism matches velora 1:1).

import { css } from 'lit';

export const projectsLayoutStyles = css`
  :host {
    display: block;
  }

  .layout {
    display: flex;
    gap: 1.5rem;
    padding: var(--theme-space-6, 24px);
    padding-top: 0;
    max-width: 1200px;
    margin: 0 auto;
  }

  .content {
    flex: 1;
    min-width: 0;
  }

  .loading {
    display: flex;
    align-items: center;
    justify-content: center;
    padding: var(--theme-space-8, 48px) 0;
  }

  projects-sidebar {
    width: 220px;
    flex-shrink: 0;
    position: sticky;
    top: var(--theme-space-6, 24px);
    align-self: flex-start;
  }

  .mobile-toolbar {
    display: none;
  }

  .menu-btn {
    display: none;
  }

  @media (max-width: 768px) {
    .layout {
      flex-direction: column;
      padding: 1rem;
      padding-top: calc(107px + 1rem);
    }

    .mobile-toolbar {
      display: flex;
      position: sticky;
      top: 55px;
      z-index: 1550;
      background: var(--theme-color-surface);
      border-bottom: 1px solid var(--theme-color-border);
      padding: 0 1rem;
      height: 52px;
      align-items: center;
      justify-content: space-between;
    }

    .menu-btn {
      display: inline-flex;
      background: transparent;
      border: none;
      cursor: pointer;
      padding: 0.5rem;
      border-radius: 6px;
      color: var(--theme-color-text-primary);
      align-items: center;
      justify-content: center;
      transition: background-color 0.2s ease;
    }

    .menu-btn:hover {
      background: var(--theme-color-background);
    }

    .menu-btn svg {
      width: 24px;
      height: 24px;
    }

    projects-sidebar {
      position: fixed;
      top: 107px;
      left: 0;
      right: 0;
      bottom: 0;
      width: auto;
      height: calc(var(--full-vh, 100vh) - 107px);
      transform: translateX(-100%);
      visibility: hidden;
      z-index: 1500;
      background: var(--theme-color-surface);
      box-shadow: var(--theme-shadow-lg, var(--theme-shadow-md));
      overflow-y: auto;
    }

    .layout.drawer-open projects-sidebar {
      transform: translateX(0);
      visibility: visible;
    }

    .layout.drawer-animated projects-sidebar {
      transition: transform 0.3s ease, visibility 0s linear 0.3s;
    }

    .layout.drawer-animated.drawer-open projects-sidebar {
      transition: transform 0.3s ease;
    }
  }

  /* The app-component header height is width-independent, so the
     offsets match the 768px block; the block exists to mirror velora's
     two-breakpoint mechanism. */
  @media (max-width: 640px) {
    .layout {
      padding-top: calc(107px + 1rem);
    }

    .mobile-toolbar {
      top: 55px;
    }

    projects-sidebar {
      top: 107px;
      height: calc(var(--full-vh, 100vh) - 107px);
    }
  }
`;
```

**Verify:** `bunx tsc --noEmit` (or wait for Task 5.1's build)
**Commit:** `feat(projects): add projects-layout styles with mobile drawer offsets`

### Task 1.3: Sidebar styles
**File:** `app/ui/src/pages/projects/projects-sidebar.styles.ts` (NEW)
**Test:** none
**Depends:** none

```typescript
// app/ui/src/pages/projects/projects-sidebar.styles.ts
//
// Styles for the projects menu sidebar: a vertical nav with two items
// (Projects / Platforms), enlarged on mobile inside the drawer.

import { css } from 'lit';

export const projectsSidebarStyles = css`
  :host {
    display: block;
  }

  .nav {
    display: flex;
    flex-direction: column;
    gap: 4px;
    padding: 8px;
  }

  .nav-item {
    display: flex;
    align-items: center;
    gap: 0.75rem;
    width: 100%;
    padding: 0.625rem 0.875rem;
    background: transparent;
    border: none;
    border-radius: 6px;
    cursor: pointer;
    color: var(--theme-color-text-primary);
    font-family: inherit;
    font-size: 0.9375rem;
    text-align: left;
    transition: color 0.2s ease, background-color 0.2s ease;
  }

  .nav-item:hover {
    background: var(--theme-color-background);
  }

  .nav-item:active {
    background: var(--theme-color-surface-elevated, var(--theme-color-surface));
  }

  .nav-item.active {
    background: var(--theme-color-primary);
    color: var(--theme-color-surface);
  }

  .icon {
    width: 20px;
    height: 20px;
    flex-shrink: 0;
  }

  @media (max-width: 768px) {
    :host {
      height: 100%;
    }

    .nav {
      gap: 8px;
      padding: 1rem;
    }

    .nav-item {
      padding: 1rem 1.25rem;
      font-size: 1.125rem;
      border-radius: 10px;
      gap: 1rem;
    }

    .icon {
      width: 26px;
      height: 26px;
    }
  }
`;
```

**Verify:** `bunx tsc --noEmit`
**Commit:** `feat(projects): add projects-sidebar styles`

### Task 1.4: Grid styles
**File:** `app/ui/src/pages/projects/projects-grid.styles.ts` (NEW)
**Test:** none
**Depends:** none

```typescript
// app/ui/src/pages/projects/projects-grid.styles.ts
//
// Styles for the project card grid, extracted verbatim from the old
// projects-page static styles.

import { css } from 'lit';

export const projectsGridStyles = css`
  .cards {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
    gap: var(--theme-space-4, 12px);
  }

  /* The whole card is the click target; the delete button sits inside
     its header row, top-right, and stops propagation so it never
     triggers navigation. */
  .card {
    display: flex;
    flex-direction: column;
    gap: var(--theme-space-2, 8px);
    padding: var(--theme-space-4, 12px);
    background: var(--theme-color-surface-raised);
    border: 1px solid var(--theme-color-border);
    border-radius: var(--theme-color-radius-md, 8px);
    cursor: pointer;
    transition:
      border-color 0.15s ease,
      box-shadow 0.15s ease;
  }

  .card:hover,
  .card:focus-visible {
    border-color: var(--theme-color-border-strong);
    box-shadow: var(--theme-elevation-1);
    outline: none;
  }

  .card-head {
    display: flex;
    align-items: center;
    gap: var(--theme-space-2, 8px);
  }

  .card-delete::part(button) {
    color: var(--theme-color-error);
  }

  .card-delete:hover::part(button) {
    background: var(--theme-color-error-soft, transparent);
  }

  .name {
    flex: 1;
    min-width: 0;
    font-weight: 600;
    color: var(--theme-color-text-primary);
    overflow: hidden;
    text-overflow: ellipsis;
    white-space: nowrap;
  }

  .date {
    font-size: 0.85rem;
    color: var(--theme-color-text-muted);
  }

  .flavor {
    font-size: 0.85rem;
    color: var(--theme-color-text-muted);
  }
`;
```

**Verify:** `bunx tsc --noEmit`
**Commit:** `feat(projects): add projects-grid styles (card grid extracted from projects-page)`

---

## Batch 2: Section components (parallel — 2 implementers)

### Task 2.1: Sidebar component
**File:** `app/ui/src/pages/projects/projects-sidebar.ts` (NEW)
**Test:** `app/ui/src/pages/projects/projects-sidebar.test.ts` (Task 4.3)
**Depends:** 1.3

```typescript
// app/ui/src/pages/projects/projects-sidebar.ts
//
// Dumb nav view of the projects menu: two items (Projects /
// Platforms). Property-driven (`activeSection`), event-driven
// (`section-change`, bubbling + composed so it crosses the layout's
// shadow boundary). Mirrors velora's dashboard-sidebar.

import { LitElement, html, type TemplateResult } from 'lit';
import { customElement, property } from 'lit/decorators.js';
import { msg } from '@lit/localize';
import { localized } from '@/features/localization';
import { projectsSidebarStyles } from './projects-sidebar.styles';

/** One section of the projects menu. */
export type ProjectsSection = 'projects' | 'platforms';

@customElement('projects-sidebar')
@localized()
export class ProjectsSidebar extends LitElement {
  @property({ type: String })
  activeSection: ProjectsSection = 'projects';

  private _handleSectionClick(section: ProjectsSection): void {
    this.dispatchEvent(
      new CustomEvent<ProjectsSection>('section-change', {
        detail: section,
        bubbles: true,
        composed: true,
      })
    );
  }

  private _renderIcon(section: ProjectsSection): TemplateResult {
    if (section === 'projects') {
      // Box: a plugin package.
      return html`
        <svg
          class="icon"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
          aria-hidden="true"
        >
          <path d="M20 7l-8-4-8 4 8 4 8-4z"></path>
          <path d="M4 7v10l8 4 8-4V7"></path>
        </svg>
      `;
    }
    // Layers: a platform stack.
    return html`
      <svg
        class="icon"
        viewBox="0 0 24 24"
        fill="none"
        stroke="currentColor"
        stroke-width="2"
        stroke-linecap="round"
        stroke-linejoin="round"
        aria-hidden="true"
      >
        <rect x="3" y="4" width="18" height="7" rx="1"></rect>
        <rect x="3" y="13" width="18" height="7" rx="1"></rect>
      </svg>
    `;
  }

  private _renderItem(section: ProjectsSection, label: string) {
    const isActive = section === this.activeSection;
    return html`
      <button
        class=${isActive ? 'nav-item active' : 'nav-item'}
        aria-current=${isActive ? 'page' : 'false'}
        @click=${() => this._handleSectionClick(section)}
      >
        ${this._renderIcon(section)}
        <span class="label">${label}</span>
      </button>
    `;
  }

  render() {
    return html`
      <div class="sidebar">
        <nav class="nav">
          ${this._renderItem('projects', msg('Projects'))}
          ${this._renderItem('platforms', msg('Platforms'))}
        </nav>
      </div>
    `;
  }

  static styles = projectsSidebarStyles;
}

declare global {
  interface HTMLElementTagNameMap {
    'projects-sidebar': ProjectsSidebar;
  }
}
```

**Verify:** `bunx tsc --noEmit`
**Commit:** `feat(projects): add projects-sidebar nav component`

### Task 2.2: Grid component
**File:** `app/ui/src/pages/projects/projects-grid.ts` (NEW)
**Test:** covered via `projects-page.test.ts` (Task 4.4) — no dedicated test file
**Depends:** 1.4

```typescript
// app/ui/src/pages/projects/projects-grid.ts
//
// Dumb card grid of one menu section. The layout passes the
// already-filtered project list; `mode` only selects the flavor label
// wording (mirrors velora's subscriptions-grid mode="user|all").
// Card actions are dispatched as bubbling + composed events
// (`card-settings`, `card-delete`) so the page hosting the dialogs
// can listen through the layout's shadow boundary; navigation is
// handled here directly.

import { LitElement, html } from 'lit';
import { customElement, property } from 'lit/decorators.js';
import { msg, str as msgStr } from '@lit/localize';
import { localized } from '@/features/localization';
import { navigate } from '@/shared/services/router.service';
import type { ProjectView } from '@/shared/types/atlas';
import { projectsGridStyles } from './projects-grid.styles';
import '@/shared/components/ui-button';

@customElement('projects-grid')
@localized()
export class ProjectsGrid extends LitElement {
  /** The section whose cards are rendered. */
  @property({ type: String }) mode: 'projects' | 'platforms' = 'projects';

  /** The (already flavor-filtered) projects to render. */
  @property({ type: Array }) projects: ProjectView[] = [];

  private _open(project: ProjectView): void {
    navigate(`/atlas/${encodeURIComponent(project.name)}`);
  }

  private _emit(type: string, project: ProjectView): void {
    this.dispatchEvent(
      new CustomEvent<ProjectView>(type, {
        detail: project,
        bubbles: true,
        composed: true,
      })
    );
  }

  /** The muted flavor line under the card name. */
  private _flavorLabel(project: ProjectView): string {
    if (this.mode === 'platforms') return msg('Platform');
    return project.hostProject !== null
      ? msg(msgStr`Platform: ${project.hostProject}`)
      : msg('Plugin');
  }

  private _card(project: ProjectView) {
    return html`
      <div
        class="card"
        role="button"
        tabindex="0"
        aria-label=${project.name}
        @click=${() => this._open(project)}
        @keydown=${(e: KeyboardEvent) => {
          // The delete button lives inside the card; only react to
          // keys pressed on the card surface itself.
          if (e.target !== e.currentTarget) return;
          if (e.key === 'Enter' || e.key === ' ') {
            e.preventDefault();
            this._open(project);
          }
        }}
      >
        <div class="card-head">
          <span class="name">${project.name}</span>
          <ui-button
            class="card-settings"
            variant="ghost"
            size="sm"
            icon="settings"
            label=${msg('Project settings')}
            @click=${(e: MouseEvent) => {
              e.stopPropagation();
              this._emit('card-settings', project);
            }}
          ></ui-button>
          <ui-button
            class="card-delete"
            variant="ghost"
            size="sm"
            icon="trash"
            label=${msg('Delete project')}
            @click=${(e: MouseEvent) => {
              e.stopPropagation();
              this._emit('card-delete', project);
            }}
          ></ui-button>
        </div>
        <span class="flavor">${this._flavorLabel(project)}</span>
        <span class="date"
          >${new Date(project.createdAt).toLocaleDateString()}</span
        >
      </div>
    `;
  }

  render() {
    return html`<div class="cards">
      ${this.projects.map((project) => this._card(project))}
    </div>`;
  }

  static styles = projectsGridStyles;
}

declare global {
  interface HTMLElementTagNameMap {
    'projects-grid': ProjectsGrid;
  }
}
```

**Verify:** `bunx tsc --noEmit`
**Commit:** `feat(projects): add projects-grid card component with platform labels`

---

## Batch 3: Layout, page rewrite, string renames (parallel — 4 implementers)

### Task 3.1: Layout component
**File:** `app/ui/src/pages/projects/projects-layout.ts` (NEW)
**Test:** `app/ui/src/pages/projects/projects-layout.test.ts` (Task 4.2)
**Depends:** 1.2, 2.1, 2.2

```typescript
// app/ui/src/pages/projects/projects-layout.ts
//
// State owner of the projects menu: active section, mobile drawer.
// Renders the sidebar and the active section's grid; loading / error /
// empty states are rendered per active section. Data comes in as plain
// properties from projects-page (which owns the ProjectsController);
// user intents go back up as bubbling + composed events:
// `add-project`, `retry`, `card-settings`, `card-delete`.
//
// Mobile drawer mechanism copied from velora's dashboard-layout:
// matchMedia('(max-width: 768px)') resets drawer state on desktop,
// Escape closes the drawer, body scroll is locked while open, and
// `_drawerAnimated` is set BEFORE `_drawerOpen` flips so the first
// open also animates. Selecting a different section closes the
// drawer; re-selecting the same section keeps it open.

import { LitElement, html, type TemplateResult } from 'lit';
import { customElement, property, state } from 'lit/decorators.js';
import { msg } from '@lit/localize';
import { localized } from '@/features/localization';
import type { ProjectView } from '@/shared/types/atlas';
import { projectsLayoutStyles } from './projects-layout.styles';
import './projects-sidebar';
import './projects-grid';
import type { ProjectsSection } from './projects-sidebar';
import '@/shared/components/ui-button';
import '@/shared/components/ui-empty-state';
import '@/shared/components/ui-spinner';

@customElement('projects-layout')
@localized()
export class ProjectsLayout extends LitElement {
  /** True while the project list is loading. */
  @property({ type: Boolean }) loading = false;

  /** Load failure message; null on success. */
  @property({ type: String }) error: string | null = null;

  /** Plugin-flavor projects (the "Projects" section). */
  @property({ type: Array }) pluginProjects: ProjectView[] = [];

  /** Host-flavor projects (the "Platforms" section). */
  @property({ type: Array }) hostProjects: ProjectView[] = [];

  @state() private _activeSection: ProjectsSection = 'projects';
  @state() private _drawerOpen = false;
  @state() private _drawerAnimated = false;

  private _mq = window.matchMedia('(max-width: 768px)');

  connectedCallback(): void {
    super.connectedCallback();
    document.addEventListener('keydown', this._handleKeyDown);
    this._mq.addEventListener('change', this._handleBreakpointChange);
  }

  disconnectedCallback(): void {
    super.disconnectedCallback();
    document.removeEventListener('keydown', this._handleKeyDown);
    this._mq.removeEventListener('change', this._handleBreakpointChange);
    document.body.style.overflow = '';
  }

  private _handleBreakpointChange = (e: MediaQueryListEvent): void => {
    if (!e.matches) {
      this._closeDrawer();
      this._drawerAnimated = false;
    }
  };

  private _handleKeyDown = (e: KeyboardEvent): void => {
    if (e.key !== 'Escape') return;
    this._closeDrawer();
  };

  private _closeDrawer(): void {
    this._drawerOpen = false;
    document.body.style.overflow = '';
  }

  private _toggleDrawer = (): void => {
    this._drawerAnimated = true;
    this._drawerOpen = !this._drawerOpen;
    document.body.style.overflow = this._drawerOpen ? 'hidden' : '';
  };

  private _handleSection(event: CustomEvent<ProjectsSection>): void {
    const next = event.detail;
    // Same-section reselect keeps the drawer open (velora behavior).
    if (next === this._activeSection) return;
    this._activeSection = next;
    this._closeDrawer();
  }

  private _dispatch(type: string): void {
    this.dispatchEvent(new CustomEvent(type, { bubbles: true, composed: true }));
  }

  private _renderSection(): TemplateResult {
    if (this.error !== null && this.error !== '') {
      return html`
        <ui-empty-state
          icon="warning"
          heading=${msg('Failed to load projects')}
        >
          <p>${this.error}</p>
          <ui-button @click=${() => this._dispatch('retry')}>
            ${msg('Retry')}
          </ui-button>
        </ui-empty-state>
      `;
    }
    if (this.loading) {
      return html`
        <div class="loading">
          <ui-spinner label=${msg('Loading projects…')}></ui-spinner>
        </div>
      `;
    }
    const projects =
      this._activeSection === 'projects'
        ? this.pluginProjects
        : this.hostProjects;
    if (projects.length === 0) {
      return this._activeSection === 'projects'
        ? html`
            <ui-empty-state icon="package" heading=${msg('No projects yet')}>
              <p>${msg('Import a harness plugin to build its atlas.')}</p>
              <ui-button variant="primary" @click=${() => this._dispatch('add-project')}>
                ${msg('Add project')}
              </ui-button>
            </ui-empty-state>
          `
        : html`
            <ui-empty-state icon="package" heading=${msg('No platforms yet')}>
              <p>${msg('Import a platform to store its surfaces.')}</p>
              <ui-button variant="primary" @click=${() => this._dispatch('add-project')}>
                ${msg('Add project')}
              </ui-button>
            </ui-empty-state>
          `;
    }
    return html`<projects-grid
      mode=${this._activeSection}
      .projects=${projects}
    ></projects-grid>`;
  }

  render() {
    const layoutClass = `layout${this._drawerOpen ? ' drawer-open' : ''}${
      this._drawerAnimated ? ' drawer-animated' : ''
    }`;
    return html`
      <div class="mobile-toolbar">
        <button
          class="menu-btn"
          @click=${this._toggleDrawer}
          aria-label=${this._drawerOpen ? msg('Close menu') : msg('Menu')}
        >
          ${this._drawerOpen
            ? html`<svg
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
                aria-hidden="true"
              >
                <line x1="18" y1="6" x2="6" y2="18"></line>
                <line x1="6" y1="6" x2="18" y2="18"></line>
              </svg>`
            : html`<svg
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
                aria-hidden="true"
              >
                <line x1="3" y1="6" x2="21" y2="6"></line>
                <line x1="3" y1="12" x2="21" y2="12"></line>
                <line x1="3" y1="18" x2="21" y2="18"></line>
              </svg>`}
        </button>
      </div>
      <div class=${layoutClass}>
        <projects-sidebar
          .activeSection=${this._activeSection}
          @section-change=${this._handleSection}
        ></projects-sidebar>
        <main class="content">${this._renderSection()}</main>
      </div>
    `;
  }

  static styles = projectsLayoutStyles;
}

declare global {
  interface HTMLElementTagNameMap {
    'projects-layout': ProjectsLayout;
  }
}
```

Note: `nothing` is NOT imported (the code above does not use it) — the lit import line is exactly `import { LitElement, html, type TemplateResult } from 'lit';`.

**Verify:** `bunx tsc --noEmit`
**Commit:** `feat(projects): add projects-layout with mobile drawer menu state`

### Task 3.2: Rewrite projects-page as thin wrapper
**File:** `app/ui/src/pages/projects-page.ts` (REWRITE)
**Test:** `app/ui/src/pages/projects-page.test.ts` (Task 4.4)
**Depends:** 3.1

Full new content:

```typescript
// app/ui/src/pages/projects-page.ts
//
// Projects entry screen: header actions plus the two-section menu
// (<projects-layout>: Projects / Platforms). The page owns the
// ProjectsController and every dialog (import, delete, per-project
// settings, global defaults); the layout owns menu/drawer state and
// asks the page to act via bubbling + composed events.

import { LitElement, html, css, nothing } from 'lit';
import { customElement, property, state } from 'lit/decorators.js';
import { msg } from '@lit/localize';
import { str as msgStr } from '@lit/localize';
import { localized } from '@/features/localization';
import { edgeKindLabel, kindLabel } from '@/features/localization/data/kind-labels';
import {
  emptyColourSettings,
  FACTORY_EDGE_KIND_COLOURS,
  resolveEdgeKindColourWithSource,
  resolveKindColourWithSource,
} from '@/features/canvas/services/colours';
import type {
  ColourSettings,
  DisplayMode,
  EdgeModeMap,
  ProjectFlavor,
  ProjectView,
} from '@/shared/types/atlas';
import { ProjectsController } from './projects.controller';
import './projects/projects-layout';
import '@/shared/components/ui-button';
import '@/shared/components/ui-card';
import '@/shared/components/ui-empty-state';
import '@/shared/components/ui-spinner';
import '@/shared/components/modal-dialog';
import '@/shared/components/colour-picker';
import '@/shared/components/ui-select';
import '@/features/import/import-dialog';

/** Edge kinds that can be given a default colour (the backend
   EdgeKind enum; no snapshot is open here to derive them from). */
const EDGE_KINDS = ['runs'] as const;

/** The factory defaults as a provenance baseline for edge-kind rows:
 * a draft value equal to the factory colour reads as `default` (the
 * user never chose it), a diverging one as `override`. Mirrors the
 * seed left by migrations 0007 + 0008. */
const FACTORY_COLOUR_BASELINE: ColourSettings = {
  ...emptyColourSettings(),
  edgeKinds: FACTORY_EDGE_KIND_COLOURS,
};

/**
 * Projects page — the home route. Header actions + the sectioned
 * project menu; the atlas lives at /atlas/:projectId.
 */
@customElement('projects-page')
@localized()
export class ProjectsPage extends LitElement {
  private controller = new ProjectsController(this);

  @property() initialized = false;

  @state() private modalOpen = false;
  @state() private deleteTarget: ProjectView | null = null;
  @state() private deleting = false;
  @state() private deleteError = '';

  // Per-project settings dialog state: flavor + platform designation.
  @state() private settingsTarget: ProjectView | null = null;
  @state() private savingSettings = false;
  @state() private settingsError = '';
  @state() private draftFlavor: ProjectFlavor = 'plugin';
  @state() private draftHostProject: string | null = null;

  // Global default settings dialog state: display modes and colours
  // share one dialog and one draft; the backend keeps the two PUT
  // endpoints separate and both fire on save.
  @state() private defaultsOpen = false;
  @state() private savingDefaults = false;
  @state() private defaultsError = '';
  @state() private draftModes: EdgeModeMap = {};
  @state() private draftKinds: Record<string, string> = {};
  @state() private draftEdgeKinds: Record<string, string> = {};
  @state() private draftDirty = false;

  protected willUpdate(): void {
    if (!this.initialized) {
      this.initialized = true;
      void this.controller.init();
    }
  }

  private openModal(): void {
    this.modalOpen = true;
  }

  private closeModal(): void {
    this.modalOpen = false;
  }

  private openDeleteModal(project: ProjectView): void {
    this.deleteTarget = project;
    this.deleteError = '';
  }

  private closeDeleteModal(): void {
    this.deleteTarget = null;
    this.deleteError = '';
  }

  private openSettingsModal(project: ProjectView): void {
    this.settingsTarget = project;
    this.draftFlavor = project.flavor;
    this.draftHostProject = project.hostProject;
    this.settingsError = '';
  }

  private closeSettingsModal(): void {
    this.settingsTarget = null;
    this.settingsError = '';
  }

  private async submitSettings(): Promise<void> {
    if (!this.settingsTarget) return;
    this.settingsError = '';
    this.savingSettings = true;
    try {
      await this.controller.updateProject(this.settingsTarget.name, {
        flavor: this.draftFlavor,
        hostProject: this.draftHostProject,
      });
      this.settingsTarget = null;
    } catch (err) {
      this.settingsError = err instanceof Error ? err.message : String(err);
    } finally {
      this.savingSettings = false;
    }
  }

  private openDefaultsModal(): void {
    this.defaultsOpen = true;
    this.defaultsError = '';
    this.draftModes = { ...this.controller.defaultSettings.edgeModes };
    this.draftKinds = { ...this.controller.defaultSettings.kinds };
    this.draftEdgeKinds = { ...this.controller.defaultSettings.edgeKinds };
    this.draftDirty = false;
    if (!this.controller.defaultsLoaded) {
      void this.controller.loadDefaults().then(() => {
        // Fresh load finished after opening; adopt it unless the user
        // already started editing the draft.
        if (!this.draftDirty) {
          this.draftModes = { ...this.controller.defaultSettings.edgeModes };
          this.draftKinds = { ...this.controller.defaultSettings.kinds };
          this.draftEdgeKinds = {
            ...this.controller.defaultSettings.edgeKinds,
          };
        }
      });
    }
  }

  private closeDefaultsModal(): void {
    this.defaultsOpen = false;
    this.defaultsError = '';
  }

  /** One error channel for the defaults dialog (load or save). */
  private get dialogError(): string {
    return this.defaultsError || this.controller.defaultsError || '';
  }

  /** Save is blocked until the stored defaults have actually loaded:
   * saving the untouched initial draft (load still in flight or
   * failed) would push empty maps over the stored document — the bug
   * that erased the factory `runs` seed in the live database. The
   * controller flips `defaultsLoaded` only on a successful load. */
  private get defaultsSaveBlocked(): boolean {
    return !this.controller.defaultsLoaded;
  }

  /** Inline status line of the defaults dialog: the load error while
   * blocked by a failure, a loading hint while the load is in flight,
   * nothing once the defaults have arrived. */
  private renderDefaultsStatus() {
    if (this.dialogError !== '') {
      return html`<p class="defaults-error">${this.dialogError}</p>`;
    }
    if (this.defaultsSaveBlocked) {
      return html`<p class="defaults-hint">
        ${msg('Loading current settings…')}
      </p>`;
    }
    return '';
  }

  private setDraftMode(kind: string, mode: DisplayMode): void {
    this.draftModes = { ...this.draftModes, [kind]: mode };
    this.draftDirty = true;
  }

  private setDraftKindColour(kind: string, token: string | null): void {
    const next = { ...this.draftKinds };
    if (token === null) delete next[kind];
    else next[kind] = token;
    this.draftKinds = next;
    this.draftDirty = true;
  }

  private setDraftEdgeKindColour(kind: string, token: string | null): void {
    const next = { ...this.draftEdgeKinds };
    if (token === null) delete next[kind];
    else next[kind] = token;
    this.draftEdgeKinds = next;
    this.draftDirty = true;
  }

  /** Edge-kind rows in the defaults dialog: the static list first,
   * then any stored keys the list doesn't know — so no stored value
   * is ever invisible. */
  private get edgeKindRows(): string[] {
    return [
      ...EDGE_KINDS,
      ...Object.keys(this.draftEdgeKinds).filter(
        (kind) => !(EDGE_KINDS as readonly string[]).includes(kind)
      ),
    ];
  }

  /** One Links row: colour picker with factory-baseline provenance
   * plus the Thread/Block display-mode select. */
  private renderEdgeKindRow(kind: string) {
    // The draft is compared against the factory seed: equal →
    // `default` (dashed), diverging → `override`, absent → the
    // factory colour as `default` (reset deletes the key and the row
    // keeps showing the factory colour — only kinds outside the
    // factory map fall back to the theme stroke).
    const resolved = resolveEdgeKindColourWithSource(
      kind,
      { ...emptyColourSettings(), edgeKinds: this.draftEdgeKinds },
      FACTORY_COLOUR_BASELINE
    );
    return html`
      <li class="colour-row">
        <span class="colour-name">${edgeKindLabel(kind)}</span>
        <colour-picker
          .value=${resolved.token}
          .source=${resolved.source}
          .defaultTooltip=${`${msg('Default')} (${edgeKindLabel(kind)})`}
          resetLabel=${msg('Reset')}
          .triggerLabel=${msg('Colour')}
          @colour-change=${(e: CustomEvent) =>
            this.setDraftEdgeKindColour(
              kind,
              (e as CustomEvent<{ value: string | null }>).detail.value
            )}
        ></colour-picker>
        <ui-select
          class="mode-select"
          .options=${[
            { value: 'thread', label: msg('Thread') },
            { value: 'block', label: msg('Block') },
          ]}
          .value=${this.draftModes[kind] ?? 'thread'}
          @change=${(e: CustomEvent) => {
            this.setDraftMode(
              kind,
              (e as CustomEvent<{ value: string }>).detail
                .value as DisplayMode
            );
          }}
        ></ui-select>
      </li>
    `;
  }

  private async submitSaveDefaults(): Promise<void> {
    // Never save an unloaded draft: the disabled button already blocks
    // clicks, this keeps programmatic invocations honest too.
    if (this.defaultsSaveBlocked) return;
    this.defaultsError = '';
    this.savingDefaults = true;
    try {
      // Defaults only cover the type level: overrides and block maps
      // are omitted (the backend fills missing maps with empty).
      await this.controller.saveDefaults(this.draftModes, {
        kinds: this.draftKinds,
        edgeKinds: this.draftEdgeKinds,
      });
      this.defaultsOpen = false;
    } catch (err) {
      this.defaultsError = err instanceof Error ? err.message : String(err);
    } finally {
      this.savingDefaults = false;
    }
  }

  private async submitDelete(): Promise<void> {
    if (!this.deleteTarget) return;
    this.deleteError = '';
    this.deleting = true;
    try {
      await this.controller.remove(this.deleteTarget.name);
      this.deleteTarget = null;
    } catch (err) {
      this.deleteError = err instanceof Error ? err.message : String(err);
    } finally {
      this.deleting = false;
    }
  }

  render() {
    return html`
      <div class="page">
        <header class="header">
          <h1>${msg('Projects')}</h1>
          <div class="header-actions">
            <ui-button @click=${() => this.openDefaultsModal()}>
              ${msg('Default settings')}
            </ui-button>
            <ui-button variant="primary" @click=${() => this.openModal()}>
              ${msg('Add project')}
            </ui-button>
          </div>
        </header>
        <projects-layout
          .loading=${this.controller.loading}
          .error=${this.controller.error}
          .pluginProjects=${this.controller.pluginProjects}
          .hostProjects=${this.controller.hostProjects}
          @add-project=${() => this.openModal()}
          @retry=${() => void this.controller.init()}
          @card-settings=${(e: CustomEvent<ProjectView>) =>
            this.openSettingsModal(e.detail)}
          @card-delete=${(e: CustomEvent<ProjectView>) =>
            this.openDeleteModal(e.detail)}
        ></projects-layout>
      </div>

      <import-dialog
        ?open=${this.modalOpen}
        .target=${null}
        .existingLabels=${[]}
        @import-completed=${() => void this.controller.init()}
        @closed=${() => this.closeModal()}
      ></import-dialog>

      <modal-dialog
        heading=${msg('Delete project')}
        ?open=${this.deleteTarget !== null}
        ?busy=${this.deleting}
        @modal-close=${() => this.closeDeleteModal()}
      >
        <p class="delete-text">
          ${msg(
            msgStr`Delete "${this.deleteTarget?.name ?? ''}" and all of its versions? This cannot be undone.`
          )}
        </p>
        ${this.deleteError === ''
          ? ''
          : html`<p class="delete-error">${this.deleteError}</p>`}
        <ui-button slot="footer" @click=${() => this.closeDeleteModal()}>
          ${msg('Cancel')}
        </ui-button>
        <ui-button
          slot="footer"
          variant="danger"
          ?loading=${this.deleting}
          @click=${() => void this.submitDelete()}
        >
          ${msg('Delete')}
        </ui-button>
      </modal-dialog>

      <modal-dialog
        heading=${msg('Project settings')}
        ?open=${this.settingsTarget !== null}
        ?busy=${this.savingSettings}
        @modal-close=${() => this.closeSettingsModal()}
      >
        ${this.settingsTarget !== null
          ? html`
              <label class="settings-row">
                <span>${msg('Flavor')}</span>
                <ui-select
                  .options=${[
                    { value: 'plugin', label: msg('Plugin') },
                    { value: 'host', label: msg('Platform') },
                  ]}
                  .value=${this.draftFlavor}
                  @change=${(e: CustomEvent) => {
                    this.draftFlavor = (e as CustomEvent<{ value: string }>)
                      .detail.value as ProjectFlavor;
                  }}
                ></ui-select>
              </label>
              <label class="settings-row">
                <span>${msg('Platform')}</span>
                <ui-select
                  .options=${[
                    { value: '', label: msg('None (same project)') },
                    ...this.controller.projects
                      .filter((p) => p.name !== this.settingsTarget?.name)
                      .map((p) => ({ value: p.name, label: p.name })),
                  ]}
                  .value=${this.draftHostProject ?? ''}
                  @change=${(e: CustomEvent) => {
                    const value = (e as CustomEvent<{ value: string }>)
                      .detail.value;
                    this.draftHostProject = value === '' ? null : value;
                  }}
                ></ui-select>
              </label>
            `
          : nothing}
        ${this.settingsError === ''
          ? ''
          : html`<p class="delete-error">${this.settingsError}</p>`}
        <ui-button slot="footer" @click=${() => this.closeSettingsModal()}>
          ${msg('Cancel')}
        </ui-button>
        <ui-button
          slot="footer"
          variant="primary"
          ?loading=${this.savingSettings}
          @click=${() => void this.submitSettings()}
        >
          ${msg('Save')}
        </ui-button>
      </modal-dialog>

      <modal-dialog
        heading=${msg('Default settings')}
        style="--modal-max-width: 640px"
        ?open=${this.defaultsOpen}
        ?busy=${this.savingDefaults}
        @modal-close=${() => this.closeDefaultsModal()}
      >
        <p class="defaults-hint">
          ${msg('These settings are applied to a project when it is added.')}
          <br />
          ${msg('Existing projects keep their own copy and are not affected.')}
        </p>
        ${this.renderDefaultsStatus()}
        <h3 class="colours-section">${msg('Components')}</h3>
        <ul class="colour-rows">
          ${this.controller.defaultKinds.map((kind) => {
            // The defaults doc IS the baseline here: a draft entry is
            // an explicit override; an absent key falls back to the
            // descriptor colour (default) or unset.
            const resolved = resolveKindColourWithSource(kind.name, kind, {
              ...emptyColourSettings(),
              kinds: this.draftKinds,
            });
            return html`
              <li class="colour-row">
                <span class="colour-name">${kindLabel(kind.name, kind.label)}</span>
                <colour-picker
                  .value=${resolved.token}
                  .source=${resolved.source}
                  .defaultTooltip=${`${msg('Default')} (${kindLabel(kind.name, kind.label)})`}
                  resetLabel=${msg('Reset')}
                  .triggerLabel=${msg('Colour')}
                  @colour-change=${(e: CustomEvent) =>
                    this.setDraftKindColour(
                      kind.name,
                      (e as CustomEvent<{ value: string | null }>).detail.value
                    )}
                ></colour-picker>
              </li>
            `;
          })}
        </ul>
        <h3 class="colours-section">${msg('Links')}</h3>
        <ul class="colour-rows">
          ${this.edgeKindRows.map((kind) => this.renderEdgeKindRow(kind))}
        </ul>
        <ui-button slot="footer" @click=${() => this.closeDefaultsModal()}>
          ${msg('Cancel')}
        </ui-button>
        <ui-button
          slot="footer"
          variant="primary"
          ?loading=${this.savingDefaults}
          ?disabled=${this.defaultsSaveBlocked}
          @click=${() => void this.submitSaveDefaults()}
        >
          ${msg('Save')}
        </ui-button>
      </modal-dialog>
    `;
  }

  static styles = css`
    :host {
      display: block;
    }
    .page {
      max-width: 1200px;
      margin: 0 auto;
      padding: var(--theme-space-6, 24px);
      padding-bottom: 0;
    }
    .header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      margin-bottom: var(--theme-space-5, 16px);
    }
    h1 {
      margin: 0;
      font-size: 1.4rem;
      color: var(--theme-color-text-primary);
    }
    .header-actions {
      display: flex;
      align-items: center;
      gap: var(--theme-space-2, 8px);
    }
    .settings-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: var(--theme-space-2, 8px);
      margin: 0 0 var(--theme-space-3, 12px);
      color: var(--theme-color-text-primary);
    }
    .delete-text {
      margin: 0 0 var(--theme-space-3, 12px);
      color: var(--theme-color-text-primary);
    }
    .delete-error {
      margin: 0 0 var(--theme-space-3, 12px);
      color: var(--theme-color-danger, #b3261e);
    }
    @media (max-width: 640px) {
      .header {
        flex-wrap: wrap;
        row-gap: var(--theme-space-3, 12px);
      }
      .header-actions {
        flex-wrap: wrap;
      }
    }
    .defaults-hint {
      margin: 0 0 var(--theme-space-3, 12px);
      color: var(--theme-color-text-secondary, var(--theme-color-text-primary));
      font-size: 0.9rem;
      line-height: 1.5;
    }
    .defaults-error {
      margin: 0 0 var(--theme-space-3, 12px);
      color: var(--theme-color-danger, #b3261e);
    }
    /* The Thread | Block picker keeps its compact look from ui-select;
       this rule only places it in the row. */
    .mode-select {
      flex: none;
    }
    .colours-section {
      margin: var(--theme-space-3, 12px) 0 var(--theme-space-2, 8px);
      font-size: 0.9rem;
      color: var(--theme-color-text-primary);
    }
    .colour-rows {
      list-style: none;
      margin: 0;
      padding: 0;
      display: flex;
      flex-direction: column;
      gap: var(--theme-space-2, 8px);
    }
    .colour-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: var(--theme-space-2, 8px);
    }
    .colour-name {
      flex: 1;
      min-width: 0;
      color: var(--theme-color-text-primary);
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }
  `;
}

declare global {
  interface HTMLElementTagNameMap {
    'projects-page': ProjectsPage;
  }
}
```

Notes:
- Removed: `renderBody`, card grid markup/styles (moved to grid), `navigate` import. `ui-card` import kept (harmless).
- Renamed in place: flavor option `msg('Host')` → `msg('Platform')`; settings row label `msg('Host project')` → `msg('Platform')`.
- `.page` gets `padding-bottom: 0` and the layout supplies its own padding so mobile drawer offsets line up.

**Verify:** `bunx tsc --noEmit`
**Commit:** `refactor(projects): split projects-page into thin wrapper + sectioned layout`

---

### Task 3.3: compat-panel host→platform string renames
**File:** `app/ui/src/features/versions/components/compat-panel.ts` (EDIT — string literals only; no logic changes)
**Test:** `app/ui/src/features/versions/components/compat-panel.test.ts` (Task 4.6)
**Depends:** none

Apply these exact replacements of `msg()` source strings (old → new):

| # | Old source | New source |
|---|---|---|
| 1 | `The removed and added host names had identical content.` | `The removed and added platform names had identical content.` |
| 2 | `The removed and added host names are textually similar.` | `The removed and added platform names are textually similar.` |
| 3 | `Host events` | `Platform events` |
| 4 | `Tool names the plugin declares. Only names that existed in the adjacent older host tag and are gone from the current one are flagged.` | `Tool names the plugin declares. Only names that existed in the adjacent older platform tag and are gone from the current one are flagged.` |
| 5 | `Bus events the plugin compares against event.type; each must exist in the host.` | `Bus events the plugin compares against event.type; each must exist in the platform.` |
| 6 | `Hook attachment points the plugin registers via .hook(); each must be offered by the host.` | `Hook attachment points the plugin registers via .hook(); each must be offered by the platform.` |
| 7 | `The plugin declares no tools in this version, so there is nothing to compare with the host.` | `The plugin declares no tools in this version, so there is nothing to compare with the platform.` |
| 8 | `The plugin does not listen for any host events in this version, so there is nothing to check.` | `The plugin does not listen for any platform events in this version, so there is nothing to check.` |
| 9 | `Not supported by host:` | `Not supported by platform:` |
| 10 | `Missing from host:` | `Missing from platform:` |
| 11 | `Tool names the plugin uses: the adjacent older host tag still provided them, the selected tag no longer does.` | `Tool names the plugin uses: the adjacent older platform tag still provided them, the selected tag no longer does.` |
| 12 | `Event names the plugin listens for that the selected host version does not emit.` | `Event names the plugin listens for that the selected platform version does not emit.` |
| 13 | `Attachment points the plugin registers on that the selected host version does not offer.` | `Attachment points the plugin registers on that the selected platform version does not offer.` |
| 14 | `A tool the plugin declares. The adjacent older host tag still provided it; the selected tag no longer does, leaving the extension broken.` | `A tool the plugin declares. The adjacent older platform tag still provided it; the selected tag no longer does, leaving the extension broken.` |
| 15 | `A bus event the plugin listens for, matched against event.type. The selected host version does not emit it, so the handler never fires.` | `A bus event the plugin listens for, matched against event.type. The selected platform version does not emit it, so the handler never fires.` |
| 16 | `A hook attachment point the plugin registers via .hook(). The selected host version does not offer it, so the handler never runs.` | `A hook attachment point the plugin registers via .hook(). The selected platform version does not offer it, so the handler never runs.` |
| 17 | `Every referenced name exists in the host.` | `Every referenced name exists in the platform.` |
| 18 | `Missing names are renames of names from the adjacent older host tag.` | `Missing names are renames of names from the adjacent older platform tag.` |
| 19 | `Missing names with no rename successor in the host.` | `Missing names with no rename successor in the platform.` |
| 20 | `Designate a host project to check compatibility.` (appears TWICE: `renderNotFound` and `renderBody`) | `Designate a platform to check compatibility.` |
| 21 | `No host surface data for this tag.` | `No platform surface data for this tag.` |
| 22 | `Names the plugin uses that the selected host tag no longer has; each is matched to its successor from the adjacent older tag.` | `Names the plugin uses that the selected platform tag no longer has; each is matched to its successor from the adjacent older tag.` |

Do NOT rename: `getCompatHosts` import, `CompatHostsView` type, `hosts.hostProject` field access, code comments (optional), the `@opencode/plugin` SDK strings.

**Verify:** `bunx tsc --noEmit && bun test src/features/versions/components/compat-panel.test.ts` (test updated in Task 4.6; before that expect the two 'Host events' assertions to fail)
**Commit:** `refactor(compat): rename host wording to platform in UI strings`

### Task 3.4: import-dialog flavor option rename
**File:** `app/ui/src/features/import/import-dialog.ts` (EDIT — one line)
**Test:** covered by existing `import-dialog.test.ts` (verify no assertion breaks in Task 5.1)
**Depends:** none

Change line 493:

```typescript
// old
{ value: 'host', label: msg('Host (store host surfaces)') },
// new
{ value: 'host', label: msg('Platform (store platform surfaces)') },
```

The `value: 'host'` stays (internal flavor value unchanged).

**Verify:** `bunx tsc --noEmit`
**Commit:** `refactor(import): rename host flavor option label to platform`

---

## Batch 4: i18n + tests (parallel — 6 implementers; 4.1 depends on Batch 3)

### Task 4.1: i18n extract, ru.xlf targets, locale build
**Files:** `app/ui/xliff/ru.xlf` (EDIT), regenerated `src/features/localization/generated/` (build output)
**Depends:** 3.2, 3.3, 3.4 (all renamed sources must exist first)

Steps (from `app/ui`):

```sh
bun i18n:extract
# then edit xliff/ru.xlf: fill the <target> for every NEW source listed below
bun i18n:build
```

`bun i18n:extract` removes orphaned sources and appends the new ones with empty targets. Fill these new sources in `ru.xlf` (exact target text):

| Source (en) | Target (ru) |
|---|---|
| `Platforms` | `Платформы` |
| `Platform` | `Платформа` |
| `Platform: <ph id="0">${project.hostProject}</ph>` | `Платформа: <ph id="0">${project.hostProject}</ph>` |
| `Platform (store platform surfaces)` | `Платформа (хранить поверхности платформы)` |
| `No platforms yet` | `Платформ пока нет` |
| `Import a platform to store its surfaces.` | `Импортируйте платформу, чтобы сохранить её поверхности.` |
| `Menu` | `Меню` |
| `Close menu` | `Закрыть меню` |
| `Platform events` | `События платформы` |
| `Designate a platform to check compatibility.` | `Укажите платформу для проверки совместимости.` |
| `No platform surface data for this tag.` | `Нет данных о поверхности платформы для этого тега.` |
| `The removed and added platform names had identical content.` | `Удалённое и добавленное имена платформы имели одинаковое содержимое.` |
| `The removed and added platform names are textually similar.` | `Удалённое и добавленное имена платформы похожи по написанию.` |
| `Tool names the plugin declares. Only names that existed in the adjacent older platform tag and are gone from the current one are flagged.` | `Имена инструментов, объявленные плагином. Помечаются только имена, существовавшие в соседнем более старом теге платформы и исчезнувшие из текущего.` |
| `Bus events the plugin compares against event.type; each must exist in the platform.` | `События шины, которые плагин сравнивает с event.type; каждое должно существовать в платформе.` |
| `Hook attachment points the plugin registers via .hook(); each must be offered by the platform.` | `Точки подключения, которые плагин регистрирует через .hook(); каждая должна поддерживаться платформой.` |
| `The plugin declares no tools in this version, so there is nothing to compare with the platform.` | `Эта версия плагина не объявляет инструментов, поэтому сравнивать с платформой нечего.` |
| `The plugin does not listen for any platform events in this version, so there is nothing to check.` | `Эта версия плагина не подписана ни на одно событие платформы, поэтому проверять нечего.` |
| `Not supported by platform:` | `Не поддерживается платформой:` |
| `Missing from platform:` | `Отсутствует в платформе:` |
| `Tool names the plugin uses: the adjacent older platform tag still provided them, the selected tag no longer does.` | `Инструменты, которые использует плагин: соседний более старый тег платформы их ещё предоставлял, а выбранный тег — уже нет.` |
| `Event names the plugin listens for that the selected platform version does not emit.` | `События, на которые подписан плагин, но которые выбранная версия платформы не генерирует.` |
| `Attachment points the plugin registers on that the selected platform version does not offer.` | `Точки прикрепления, на которые регистрируется плагин, но которые выбранная версия платформы не предоставляет.` |
| `A tool the plugin declares. The adjacent older platform tag still provided it; the selected tag no longer does, leaving the extension broken.` | `Инструмент, который объявляет плагин. Соседний более старый тег платформы его ещё предоставлял, а выбранный тег — уже нет: расширение сломано.` |
| `A bus event the plugin listens for, matched against event.type. The selected platform version does not emit it, so the handler never fires.` | `Событие шины, на которое подписан плагин (сравнивается с event.type). Выбранная версия платформы его не генерирует, поэтому обработчик никогда не сработает.` |
| `A hook attachment point the plugin registers via .hook(). The selected platform version does not offer it, so the handler never runs.` | `Точка прикрепления, которую плагин регистрирует через .hook(). Выбранная версия платформы её не предоставляет, поэтому обработчик никогда не сработает.` |
| `Every referenced name exists in the platform.` | `Каждое используемое имя существует в платформе.` |
| `Missing names are renames of names from the adjacent older platform tag.` | `Отсутствующие имена — переименования имён из соседнего более старого тега платформы.` |
| `Missing names with no rename successor in the platform.` | `Отсутствующие имена без преемника в платформе.` |
| `Names the plugin uses that the selected platform tag no longer has; each is matched to its successor from the adjacent older tag.` | `Имена, которые использует плагин и которых в выбранном теге платформы больше нет; каждое сопоставлено с преемником из соседнего более старого тега.` |

The `<ph>` placeholder markup for the interpolated string must match what the extractor emits (copy the `<ph id="0">…</ph>` shape from the old `Host: …` entry).

**Verify:** `bun i18n:build && bunx tsc --noEmit && grep -c 'Платформа' xliff/ru.xlf` (≥ 5)
**Commit:** `i18n(projects): add platform strings and ru translations`

---

### Task 4.2: Layout tests
**File:** `app/ui/src/pages/projects/projects-layout.test.ts` (NEW)
**Depends:** 3.1 (component); 4.1 not required (msg falls back to source)

```typescript
// app/ui/src/pages/projects/projects-layout.test.ts
//
// bun tests for the projects menu layout: drawer open/close, Escape,
// breakpoint reset, body scroll lock, section switching and the
// per-section loading / error / empty states.

import { installDom } from '@/testing/dom';
import { describe, expect, test } from 'bun:test';
import type { ProjectView } from '@/shared/types/atlas';

installDom();

// happy-dom (21.x) does not implement ElementInternals; ui-button is
// form-associated and only reads `.form` (always null outside a form).
if (typeof HTMLElement.prototype.attachInternals !== 'function') {
  (HTMLElement.prototype as unknown as Record<string, unknown>)
    .attachInternals = function () {
      return { form: null };
    };
}

// Controllable matchMedia stand-in: the layout registers a 'change'
// listener at construction; tests fire it directly. Installed BEFORE
// any element is constructed (the layout reads matchMedia in its
// field initializer).
const mqListeners: ((e: MediaQueryListEvent) => void)[] = [];
const fakeMq = {
  matches: false,
  addEventListener: (type: string, cb: (e: MediaQueryListEvent) => void) => {
    if (type === 'change') mqListeners.push(cb);
  },
  removeEventListener: () => {},
};
window.matchMedia = (() => fakeMq) as unknown as typeof window.matchMedia;

const { ProjectsLayout } = await import('./projects-layout');
const { ProjectsSidebar } = await import('./projects-sidebar');

function project(name: string, flavor: 'plugin' | 'host'): ProjectView {
  return {
    id: 1,
    name,
    createdAt: '2026-01-01T00:00:00Z',
    flavor,
    hostProject: null,
  };
}

function makeLayout(): InstanceType<typeof ProjectsLayout> {
  const element = document.createElement(
    'projects-layout'
  ) as InstanceType<typeof ProjectsLayout>;
  document.body.appendChild(element);
  return element;
}

function layoutDiv(element: InstanceType<typeof ProjectsLayout>): Element {
  return element.shadowRoot!.querySelector('.layout')!;
}

function burger(element: InstanceType<typeof ProjectsLayout>): HTMLButtonElement {
  return element.shadowRoot!.querySelector('.menu-btn') as HTMLButtonElement;
}

function sidebar(
  element: InstanceType<typeof ProjectsLayout>
): InstanceType<typeof ProjectsSidebar> {
  return element.shadowRoot!.querySelector(
    'projects-sidebar'
  ) as unknown as InstanceType<typeof ProjectsSidebar>;
}

function selectSection(
  element: InstanceType<typeof ProjectsLayout>,
  section: string
): void {
  sidebar(element).dispatchEvent(
    new CustomEvent('section-change', {
      detail: section,
      bubbles: true,
      composed: true,
    })
  );
}

describe('projects-layout drawer', () => {
  test('renders the mobile toolbar with burger', async () => {
    const element = makeLayout();
    await element.updateComplete;
    expect(element.shadowRoot!.querySelector('.mobile-toolbar')).not.toBeNull();
    expect(burger(element)).not.toBeNull();
    element.remove();
  });

  test('burger click opens the drawer, locks body scroll and flips the aria-label', async () => {
    const element = makeLayout();
    await element.updateComplete;
    burger(element).click();
    await element.updateComplete;
    expect(layoutDiv(element).classList.contains('drawer-open')).toBe(true);
    expect(document.body.style.overflow).toBe('hidden');
    expect(burger(element).getAttribute('aria-label')).toBe('Close menu');
    element.remove();
  });

  test('second burger click closes the drawer and unlocks scroll', async () => {
    const element = makeLayout();
    await element.updateComplete;
    burger(element).click();
    await element.updateComplete;
    burger(element).click();
    await element.updateComplete;
    expect(layoutDiv(element).classList.contains('drawer-open')).toBe(false);
    expect(document.body.style.overflow).toBe('');
    expect(burger(element).getAttribute('aria-label')).toBe('Menu');
    element.remove();
  });

  test('Escape closes the drawer', async () => {
    const element = makeLayout();
    await element.updateComplete;
    burger(element).click();
    await element.updateComplete;
    document.dispatchEvent(new KeyboardEvent('keydown', { key: 'Escape' }));
    await element.updateComplete;
    expect(layoutDiv(element).classList.contains('drawer-open')).toBe(false);
    expect(document.body.style.overflow).toBe('');
    element.remove();
  });

  test('selecting a different section closes the drawer and swaps the grid mode', async () => {
    const element = makeLayout();
    element.pluginProjects = [project('demo', 'plugin')];
    element.hostProjects = [project('plat', 'host')];
    await element.updateComplete;
    burger(element).click();
    await element.updateComplete;

    selectSection(element, 'platforms');
    await element.updateComplete;

    expect(layoutDiv(element).classList.contains('drawer-open')).toBe(false);
    const grid = element.shadowRoot!.querySelector('projects-grid') as unknown as {
      mode: string;
      projects: ProjectView[];
    };
    expect(grid.mode).toBe('platforms');
    expect(grid.projects.map((p) => p.name)).toEqual(['plat']);
    element.remove();
  });

  test('re-selecting the same section keeps the drawer open', async () => {
    const element = makeLayout();
    await element.updateComplete;
    burger(element).click();
    await element.updateComplete;
    selectSection(element, 'projects');
    await element.updateComplete;
    expect(layoutDiv(element).classList.contains('drawer-open')).toBe(true);
    element.remove();
  });

  test('crossing back to desktop resets the drawer state', async () => {
    const element = makeLayout();
    await element.updateComplete;
    burger(element).click();
    await element.updateComplete;
    expect(layoutDiv(element).classList.contains('drawer-open')).toBe(true);

    // Simulate the media query reporting desktop again.
    for (const listener of mqListeners) {
      listener({ matches: false } as MediaQueryListEvent);
    }
    await element.updateComplete;

    expect(layoutDiv(element).classList.contains('drawer-open')).toBe(false);
    expect(layoutDiv(element).classList.contains('drawer-animated')).toBe(false);
    expect(document.body.style.overflow).toBe('');
    element.remove();
  });
});

describe('projects-layout section states', () => {
  test('loading renders a centered spinner', async () => {
    const element = makeLayout();
    element.loading = true;
    await element.updateComplete;
    expect(element.shadowRoot!.querySelector('ui-spinner')).not.toBeNull();
    element.remove();
  });

  test('error renders the empty-state with a retry that emits the retry event', async () => {
    const element = makeLayout();
    element.error = 'atlas_unreachable';
    await element.updateComplete;
    const empty = element.shadowRoot!.querySelector('ui-empty-state');
    expect(empty).not.toBeNull();
    expect(empty!.textContent).toContain('atlas_unreachable');

    let retried = false;
    element.addEventListener('retry', () => {
      retried = true;
    });
    const buttons = [
      ...element.shadowRoot!.querySelectorAll('ui-button'),
    ] as unknown as Array<HTMLElement & { shadowRoot: ShadowRoot }>;
    buttons[buttons.length - 1].shadowRoot.querySelector('button')!.click();
    expect(retried).toBe(true);
    element.remove();
  });

  test('empty platforms section shows the platforms empty state and emits add-project', async () => {
    const element = makeLayout();
    element.pluginProjects = [project('demo', 'plugin')];
    element.hostProjects = [];
    await element.updateComplete;
    selectSection(element, 'platforms');
    await element.updateComplete;

    const empty = element.shadowRoot!.querySelector('ui-empty-state')!;
    expect(empty.textContent).toContain('No platforms yet');

    let requested = false;
    element.addEventListener('add-project', () => {
      requested = true;
    });
    const add = [
      ...element.shadowRoot!.querySelectorAll('ui-button'),
    ] as unknown as Array<HTMLElement & { shadowRoot: ShadowRoot }>;
    add[add.length - 1].shadowRoot.querySelector('button')!.click();
    expect(requested).toBe(true);
    element.remove();
  });
});
```

**Verify:** `bun test src/pages/projects/projects-layout.test.ts`
**Commit:** `test(projects): add projects-layout drawer and section tests`

### Task 4.3: Sidebar tests
**File:** `app/ui/src/pages/projects/projects-sidebar.test.ts` (NEW)
**Depends:** 2.1

```typescript
// app/ui/src/pages/projects/projects-sidebar.test.ts
//
// bun tests for the projects menu sidebar: two nav items, active-class
// movement and the bubbling section-change event.

import { installDom } from '@/testing/dom';
import { describe, expect, test } from 'bun:test';

installDom();

const { ProjectsSidebar } = await import('./projects-sidebar');

type Sidebar = InstanceType<typeof ProjectsSidebar>;

function makeSidebar(): Sidebar {
  const element = document.createElement(
    'projects-sidebar'
  ) as Sidebar;
  document.body.appendChild(element);
  return element;
}

describe('projects-sidebar', () => {
  test('renders two nav items with the section labels', async () => {
    const element = makeSidebar();
    await element.updateComplete;
    const items = element.shadowRoot!.querySelectorAll('.nav-item');
    expect(items.length).toBe(2);
    const labels = Array.from(
      element.shadowRoot!.querySelectorAll('.nav-item .label')
    ).map((node) => node.textContent?.trim());
    expect(labels).toEqual(['Projects', 'Platforms']);
    element.remove();
  });

  test('marks the first item active by default', async () => {
    const element = makeSidebar();
    await element.updateComplete;
    const items = element.shadowRoot!.querySelectorAll('.nav-item');
    expect(items[0]!.classList.contains('active')).toBe(true);
    expect(items[1]!.classList.contains('active')).toBe(false);
    expect(items[0]!.getAttribute('aria-current')).toBe('page');
    element.remove();
  });

  test('moves the active class when activeSection changes', async () => {
    const element = makeSidebar();
    await element.updateComplete;
    element.activeSection = 'platforms';
    await element.updateComplete;
    const items = element.shadowRoot!.querySelectorAll('.nav-item');
    expect(items[0]!.classList.contains('active')).toBe(false);
    expect(items[1]!.classList.contains('active')).toBe(true);
    element.remove();
  });

  test('dispatches section-change with the clicked section id', async () => {
    const element = makeSidebar();
    await element.updateComplete;
    const events: CustomEvent<string>[] = [];
    const handler = (event: Event): void => {
      events.push(event as CustomEvent<string>);
    };
    element.addEventListener('section-change', handler);
    const items = element.shadowRoot!.querySelectorAll(
      '.nav-item'
    ) as NodeListOf<HTMLButtonElement>;
    items[1]!.click();
    expect(events).toHaveLength(1);
    expect(events[0]!.detail).toBe('platforms');
    expect(events[0]!.bubbles).toBe(true);
    expect(events[0]!.composed).toBe(true);
    element.removeEventListener('section-change', handler);
    element.remove();
  });

  test('lets the section-change event bubble past the sidebar boundary', async () => {
    const element = makeSidebar();
    await element.updateComplete;
    let seen: string | null = null;
    const handler = (event: Event): void => {
      seen = (event as CustomEvent<string>).detail;
    };
    document.addEventListener('section-change', handler);
    const items = element.shadowRoot!.querySelectorAll(
      '.nav-item'
    ) as NodeListOf<HTMLButtonElement>;
    items[0]!.click();
    document.removeEventListener('section-change', handler);
    expect(seen).toBe('projects');
    element.remove();
  });
});
```

**Verify:** `bun test src/pages/projects/projects-sidebar.test.ts`
**Commit:** `test(projects): add projects-sidebar tests`

### Task 4.4: Update projects-page tests
**File:** `app/ui/src/pages/projects-page.test.ts` (EDIT)
**Depends:** 3.2 (page rewrite)

The defaults-dialog `describe` block is unchanged (dialogs stay in the page's shadow root). Changes needed:

**A. Add traversal helpers** after the existing `headerButton` helper:

```typescript
function layout(
  page: InstanceType<typeof ProjectsPage>
): Element & { shadowRoot: ShadowRoot } {
  const host = page.shadowRoot!.querySelector('projects-layout');
  if (!host) throw new Error('missing projects-layout');
  return host as Element & { shadowRoot: ShadowRoot };
}

function grid(
  page: InstanceType<typeof ProjectsPage>
): Element & { shadowRoot: ShadowRoot } & { mode: string; projects: unknown[] } {
  const host = layout(page).shadowRoot.querySelector('projects-grid');
  if (!host) throw new Error('missing projects-grid');
  return host as never;
}

function cards(page: InstanceType<typeof ProjectsPage>): NodeListOf<Element> {
  return grid(page).shadowRoot.querySelectorAll('.card');
}

function cardByName(
  page: InstanceType<typeof ProjectsPage>,
  name: string
): Element {
  const card = [...cards(page)].find(
    (c) => c.querySelector('.name')?.textContent === name
  );
  if (!card) throw new Error(`missing card: ${name}`);
  return card;
}
```

**B. Replace the `describe('projects-page', ...)` block** (loading + cards + add-project tests) with:

```typescript
describe('projects-page', () => {
  test('the loading branch renders a centered ui-spinner inside the layout', async () => {
    holdListProjects = true;
    const page = new ProjectsPage();
    document.body.appendChild(page);
    await page.updateComplete;

    expect(layout(page).shadowRoot.querySelector('ui-spinner')).not.toBeNull();
    expect(layout(page).shadowRoot.querySelector('.cards')).toBeNull();

    holdListProjects = false;
    releaseListProjects!([]);
    await settle(page);
    expect(layout(page).shadowRoot.querySelector('ui-spinner')).toBeNull();
    page.remove();
  });

  test('project cards no longer offer "Import version"', async () => {
    listProjectsResult = [project('demo')];
    const page = new ProjectsPage();
    document.body.appendChild(page);
    await page.updateComplete;
    await settle(page);

    const card = cards(page)[0]!;
    expect(card).not.toBeNull();
    expect(card.querySelector('ui-button.card-import')).toBeNull();
    // Delete stays.
    expect(card.querySelector('ui-button.card-delete')).not.toBeNull();

    listProjectsResult = [];
    page.remove();
  });

  test('plugin cards keep the Plugin label; host cards show Platform in their section', async () => {
    listProjectsResult = [project('demo'), { ...project('plat'), flavor: 'host' }];
    const page = new ProjectsPage();
    document.body.appendChild(page);
    await page.updateComplete;
    await settle(page);

    expect(
      cardByName(page, 'demo').querySelector('.flavor')?.textContent?.trim()
    ).toBe('Plugin');

    // Switch to the Platforms section via the sidebar.
    const sidebar = layout(page).shadowRoot.querySelector(
      'projects-sidebar'
    ) as HTMLElement & { shadowRoot: ShadowRoot };
    const navItems = [
      ...sidebar.shadowRoot.querySelectorAll<HTMLButtonElement>('.nav-item'),
    ];
    navItems[1]!.click();
    await settle(page);

    expect(
      cardByName(page, 'plat').querySelector('.flavor')?.textContent?.trim()
    ).toBe('Platform');

    listProjectsResult = [];
    page.remove();
  });

  test('the add-project button opens the shared import dialog', async () => {
    const page = new ProjectsPage();
    document.body.appendChild(page);
    await page.updateComplete;

    headerButton(page, 'Add project').click();
    await page.updateComplete;

    const dialog = page.shadowRoot!.querySelector(
      'import-dialog'
    ) as HTMLElement & { open: boolean };
    expect(dialog).not.toBeNull();
    expect(dialog.open).toBe(true);
    // Creation flow: no target project.
    expect((dialog as unknown as { target: string | null }).target).toBeNull();

    page.remove();
  });
});
```

**C. In `describe('projects-page settings dialog', ...)`:**
- Replace the `cardSettingsButton` helper body's card lookup with `cardByName(page, name)`:

```typescript
  function cardSettingsButton(
    page: InstanceType<typeof ProjectsPage>,
    name: string
  ): HTMLButtonElement {
    const card = cardByName(page, name);
    const host = card.querySelector(
      'ui-button.card-settings'
    ) as HTMLElement & { shadowRoot: ShadowRoot };
    return host.shadowRoot.querySelector('button')!;
  }
```

- In the test `the settings button opens the dialog pre-filled from the card`: the assertion on the card flavor becomes:

```typescript
    const card = cards(page)[0]!;
    expect(card.querySelector('.flavor')?.textContent?.trim()).toBe('Plugin');
```

- In the test `the host-project select lists other projects and a None entry`: unchanged.
- Add one new test at the end of the settings describe:

```typescript
  test('the flavor option and the designation row are labelled Platform', async () => {
    listProjectsResult = [project('demo'), project('host')];
    const page = new ProjectsPage();
    document.body.appendChild(page);
    await page.updateComplete;
    await settle(page);

    cardSettingsButton(page, 'demo').click();
    await page.updateComplete;

    const modal = settingsModal(page);
    const selects = modal.querySelectorAll('ui-select');
    const flavorOptions = (
      selects[0] as unknown as { options: { value: string; label: string }[] }
    ).options;
    expect(flavorOptions.map((o) => o.label)).toEqual(['Plugin', 'Platform']);
    // The designation row label (was "Host project").
    expect(modal.textContent).toContain('Platform');

    listProjectsResult = [];
    page.remove();
  });
```

**Verify:** `bun test src/pages/projects-page.test.ts`
**Commit:** `test(projects): update page tests for the sectioned layout and platform labels`

---

### Task 4.5: Controller getter tests
**File:** `app/ui/src/pages/projects.controller.test.ts` (EDIT — append one describe block at the end; stubs untouched)
**Depends:** 1.1

Append at the end of the file:

```typescript
describe('ProjectsController flavor getters', () => {
  test('pluginProjects and hostProjects partition the list by flavor', async () => {
    const host = makeHost();
    const deps = makeDeps({
      listProjects: () =>
        Promise.resolve([
          project(1, 'micode'),
          { ...project(2, 'platform-x'), flavor: 'host' as const },
          { ...project(3, 'wrapped'), hostProject: 'platform-x' },
        ]),
    });
    const controller = new ProjectsController(host, deps);

    await controller.init();

    expect(controller.pluginProjects.map((p) => p.name)).toEqual([
      'micode',
      'wrapped',
    ]);
    expect(controller.hostProjects.map((p) => p.name)).toEqual([
      'platform-x',
    ]);
  });

  test('the getters reflect updates made through updateProject', async () => {
    const host = makeHost();
    const deps = makeDeps();
    const controller = new ProjectsController(host, deps);
    await controller.init();

    expect(controller.hostProjects).toHaveLength(0);
    await controller.updateProject('micode', { flavor: 'host' });
    expect(controller.hostProjects.map((p) => p.name)).toEqual(['micode']);
    expect(controller.pluginProjects).toHaveLength(0);
  });
});
```

**Verify:** `bun test src/pages/projects.controller.test.ts`
**Commit:** `test(projects): cover pluginProjects/hostProjects getters`

### Task 4.6: compat-panel test string update
**File:** `app/ui/src/features/versions/components/compat-panel.test.ts` (EDIT — two lines)
**Depends:** 3.3

Line 315: `expect(texts).toContain('Host events');` → `expect(texts).toContain('Platform events');`
Line 317: `(name) => name.textContent?.trim() === 'Host events'` → `(name) => name.textContent?.trim() === 'Platform events'`

Scan the rest of the file for any other `'Host`-prefixed literals and apply the same rename map (Task 3.3 table) if present.

**Verify:** `bun test src/features/versions/components/compat-panel.test.ts`
**Commit:** `test(compat): assert platform facet label`

---

## Batch 5: Full verification

### Task 5.1: Whole-suite verification
**Depends:** all previous tasks

From `app/ui`:

```sh
bun i18n:extract && bun i18n:build   # no-op check: no new untranslated sources
bun test                              # entire suite (33+ files) must pass
bun run build                         # pre-build (i18n:build + tsc) + vite build
```

Manual visual check (dev server): `cargo run` from the stack root, open `http://localhost:4100`, verify at ≤768px that the burger sits directly under the app header (adjust `top: 55px` / `top: 107px` in `projects-layout.styles.ts` if the real header measures differently — the mechanism stays, only the two numbers may need ±2px).

**Commit:** none (verification only)

---

## Rename map summary (source-of-truth for reviewers)

| Location | Old | New |
|---|---|---|
| `projects-grid.ts` card label (host flavor) | `Host project` | `Platform` |
| `projects-grid.ts` card label (plugin w/ designation) | `Host: ${name}` | `Platform: ${name}` |
| `projects-page.ts` settings flavor option | `Host` | `Platform` |
| `projects-page.ts` settings row label | `Host project` | `Platform` |
| `import-dialog.ts` flavor option | `Host (store host surfaces)` | `Platform (store platform surfaces)` |
| `compat-panel.ts` | all "host" wording (22 strings, Task 3.3 table) | "platform" wording |
| unchanged | `'host'` flavor value, `hostProject` field, `getCompatHosts`, `/compat/hosts` endpoint | unchanged |
