---
date: 2026-12-26
topic: "harness-atlas: Projects/Platforms menu on main page (velora-style)"
status: validated
---

# Design: Projects/Platforms menu on harness-atlas main page

## Problem Statement

The harness-atlas main page (`projects-page.ts`) renders one flat card grid mixing
host-flavor and plugin projects. The user wants two clearly separated menu sections —
**Projects** (Проекты) and **Platforms** (Платформы) — implemented exactly like the
subscription menu on velora's home page, including its mobile behavior. Additionally,
the term "host" should be renamed to "platform" in the UI.

## Constraints

- **No backend/model changes.** The internal flavor value `'host'`, the `hostProject`
  field, and API endpoints (`getCompatHosts`, `/api/projects/:name/compat/hosts`) keep
  their names. The rename is UI-level only (labels, i18n).
- **Replicate velora's mobile menu behavior exactly**: 768px breakpoint (CSS `@media`
  + JS `matchMedia`), sticky mobile toolbar with burger, full-width off-canvas drawer
  with 0.3s slide, body scroll lock, Escape-to-close, close on different-section
  select, state reset when crossing back to desktop, 640px offset refinement,
  `--full-vh`-based drawer height.
- **Velora's period filter / period-sheet is NOT ported** — it is subscription-domain
  specific; harness-atlas has no periods. The mobile toolbar contains only the burger.
- Stack: Lit (Shadow DOM), colocated `*.styles.ts` css templates, `@lit/localize`
  (`msg()`/`msgStr` + `@localized()`), i18n pipeline `bun i18n:extract` → `xliff/` →
  `bun i18n:build`.
- `ProjectsDeps` seam must not change (test stubs in existing tests include every
  seam member; adding members would require touching all stubs).

## Approach

Single route `/` with in-page section switching, mirroring velora's
`dashboard-layout` / `dashboard-sidebar` pattern.

Rejected alternatives:
- **Two routes** (`/projects`, `/platforms`): more router churn, deviates from the
  velora pattern the user asked to replicate exactly.
- **Tabs or a filter dropdown**: user explicitly asked for a menu, not a filter.

## Architecture

Entry chain (mirrors velora `home-page.ts` → `dashboard-layout`):

- `pages/projects-page.ts` — becomes a thin wrapper: header actions ("Add project",
  "Default settings") + renders `<projects-layout>` (lazy or direct import).
- `pages/projects/projects-layout.ts` — new component owning all menu state:
  - `_activeSection: 'projects' | 'platforms'` (default `'projects'`)
  - `_drawerOpen`, `_drawerAnimated`
  - `matchMedia('(max-width: 768px)')` listener resetting drawer state on desktop
  - keydown handler: Escape closes drawer
  - body scroll lock while drawer is open
- `pages/projects/projects-sidebar.ts` — dumb view; two nav items with icons
  ("Projects", "Platforms"), `.active` class + `aria-current="page"` on the active
  one; dispatches bubbling+composed `section-change` CustomEvent.
- `pages/projects/projects-grid.ts` — card grid extracted from current
  `projects-page` rendering, with `mode: 'plugin' | 'host'` filtering the
  controller's project list by flavor (mirrors velora `subscriptions-grid
  mode="user|all"`).
- `*.styles.ts` colocated for each new component.

## Components

- **ProjectsLayout**: state owner; renders sidebar + active section content; handles
  `section-change` (set `_activeSection`; close drawer only if the section actually
  changed — same-section reselect keeps the drawer open, exactly like velora).
- **ProjectsSidebar**: property-driven (`activeSection`), event-driven
  (`section-change`).
- **ProjectsGrid**: `mode` property; renders project cards (existing card markup,
  flavor labels updated per rename below); click → `navigate('/atlas/:projectId')`.
- **ProjectsController**: add computed getters `pluginProjects` / `hostProjects`
  (filter by `flavor`). No new deps.

## Data Flow

1. `projects-page` mounts → `ProjectsController.init()` fetches all projects.
2. Layout passes filtered lists to `projects-grid` based on `_activeSection`.
3. Sidebar click → `section-change` → layout swaps section content; on mobile,
   closes the drawer if the section changed.
4. No persistence of `_activeSection` (velora does not persist either).

## Rename map (UI only)

| Current (en / ru)                     | New (en / ru)                          |
| ------------------------------------- | -------------------------------------- |
| `Host project` / `Проект-хост`        | `Platform` / `Платформа`               |
| `Host: ${name}` / `Хост: …`           | `Platform: ${name}` / `Платформа: …`   |
| `Host` / `Хост`                       | `Platform` / `Платформа`               |
| `Host (store host surfaces)`          | `Platform (store platform surfaces)`   |
| compat-panel "host" strings           | "platform" strings (платформы)         |

Update source `msg()` strings, `xliff/ru.xlf`, regenerate locales
(`bun i18n:extract` + `bun i18n:build`).

## Mobile behavior spec (from velora, exact)

- Breakpoints: `@media (max-width: 768px)` in styles + `matchMedia('(max-width: 768px)')`
  in the layout component; a second `@media (max-width: 640px)` refines offsets.
- Desktop: `.mobile-toolbar` is `display:none`; sidebar is a normal vertical nav.
- Mobile: `.mobile-toolbar` becomes `display:flex; position:sticky; top:<header-height>px;
  z-index:1550` with a `.menu-btn` toggling inline hamburger/X SVGs.
- Sidebar becomes `position:fixed; top:<offset>px; left/right/bottom:0;
  transform:translateX(-100%); visibility:hidden; z-index:1500`; `.drawer-open` slides it
  in; `.drawer-animated` adds the 0.3s transform transition (class set at first toggle,
  like velora's `_toggleDrawer`).
- Drawer closes on: burger re-click, selecting a *different* section, Escape,
  or matchMedia reporting desktop again.
- Drawer height: `calc(var(--full-vh, 100vh) - <offset>px)`.
- **Offsets must be adapted to harness-atlas's actual header height** — velora's
  73/125px (65/117px at ≤640px) assume velora's header. Measure harness-atlas's
  `app-component` header and derive the equivalent pair.
- If harness-atlas's `app-component` lacks velora's `_applyScale`/`--full-vh` zoom
  compensation, keep the `var(--full-vh, 100vh)` fallback (works without it); adding
  zoom compensation is out of scope unless harness-atlas already has zoom logic.

## Error Handling

- Keep the controller's existing `loading` / `error` states; render them per active
  section (same treatment for both sections).
- Empty states: "No projects yet" / "No platforms yet" with the existing
  "Add project" CTA.

## Testing Strategy

Mirror velora's test suites:

- `projects-layout.test.ts`: burger open/close, drawer close on section change
  (and NOT on same-section reselect), Escape closes drawer, drawer state reset on
  breakpoint change, body scroll lock.
- `projects-sidebar.test.ts`: two nav items with correct labels, active-class
  movement, `section-change` dispatch (bubbles + composed).
- Update `projects-page.test.ts` for the new structure and renamed labels.
- No changes needed to `projects.controller.test.ts` stubs (seam unchanged); add
  cases for the new `pluginProjects`/`hostProjects` getters.
- Both new test files need the `vi.hoisted` localStorage polyfill +
  `localizationService.init()` preamble (happy-dom), same as velora's.

## Open Questions

- Exact pixel offsets for harness-atlas (derive from its header height during
  implementation; mechanism is fixed, numbers may differ from velora's 73/125/65/117).
