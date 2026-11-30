# harness-atlas Rebrand Implementation Plan

**Goal:** Replace all Kanidm-derived logo/favicon assets with original "graph peak" harness-atlas artwork, put the mark in the header, and scrub every `kanidm` reference from `app/`.

**Architecture:** Four hand-authored SVGs (logo pair on transparent bg, favicon pair on rounded tiles) become the single source of truth; PNG/ICO rasters are regenerated from them with `rsvg-convert` + ImageMagick (inkscape is NOT installed on this machine — verified). The header `.brand` anchor gets an inline, CSS-variable-themed copy of the mark. FaviconService path templates are untouched, so the light/dark swap mechanism keeps working unchanged.

**Design:** `thoughts/shared/designs/2026-11-28-harness-atlas-rebrand-design.md`

**Target project root (all paths below are relative to it):**
`/home/archuser/projects/home-repo/collection/project-stack-collection/stacks/tools/harness-atlas`

---

## Research findings (environment facts the implementer can rely on)

- `inkscape` is **not installed**. `rsvg-convert` 2.63.4, `magick` (ImageMagick 7.1.2) and `convert` ARE installed at `/usr/bin`. All raster generation uses `rsvg-convert` (SVG→PNG) and `magick` (PNG→ICO).
- `app/ui/public/manifest.webmanifest` and `app/ui/index.html` already say `harness-atlas` — **no changes needed there**.
- The old `logo-light.svg` / `logo-dark.svg` are referenced nowhere in code (grep for `assets/logo` / `logo-(light|dark)` in `app/ui/src` returns nothing) — safe to replace wholesale.
- FaviconService (`app/ui/src/features/theme/services/favicon.service.ts`) swaps `/favicon-${theme}.ico`, `/favicon-${theme}.svg`, `/favicons/apple-${theme}.png` — **file names in `app/ui/public/` must not change**.
- Localization: `lit-localize.json` has `sourceLocale: en`, `targetLocales: ["ru"]`, xliff dir `app/ui/xliff/` (only `ru.xlf` exists; `en` is the inline source). `bun run i18n:extract` regenerates `ru.xlf` preserving existing translations; `bun run build` runs `i18n:build && tsc && vite build`. Untranslated `msg()` strings fall back to source at runtime, so build never breaks on a missing target.
- Tests use `bun:test` (`import { describe, expect, test } from 'bun:test'`), run with `bun test` from `app/ui`. There is NO component-testing infra (no @open-wc/happy-dom), so the header change is verified by `tsc`/build + grep + manual DOM checks, not a unit test. Asset tasks are verified by render smoke-tests.
- Case-insensitive `kanidm` grep baseline inside `app/` (all must be gone after this plan):
  - `app/ui/src/assets/logo-light.svg`, `logo-dark.svg` (replaced in Batch 1)
  - `app/ui/public/favicon-light.svg`, `favicon-dark.svg` (replaced in Batch 1)
  - `app/build.rs` line 5 (comment fixed in Task 1.6)
  - `app/ui/src/features/localization/README.md` lines 33, 87–88 (fixed in Task 1.7)
  - Outside `app/` (allowed to stay): `docs/MVP-PLAN.md`, `openspec/changes/**`.

## Shared mark geometry (used by all 4 SVGs and the header inline SVG)

ViewBox `0 0 512 512`. A constellation of nodes converging to an apex ("graph peak"):

- Apex node: `(256, 88)` r=36
- Tier 2 nodes: `(148, 248)` r=30, `(364, 248)` r=30
- Tier 3 nodes: `(84, 408)` r=24, `(256, 408)` r=24, `(428, 408)` r=24
- 6 edges (stroke-width 24, round caps, drawn UNDER the nodes): apex→both tier-2 nodes; each tier-2 node→its two tier-3 nodes (both middle tier-3 edges converge on `(256, 408)`).
- Gradient `userSpaceOnUse` from `(84,408)` → `(428,88)` so one gradient spans the whole mark (an `objectBoundingBox` gradient would restart per shape — do not switch).
  - Light variant stops: `#ff6b35` → `#ff7a45`
  - Dark variant stops (lightened per `theme-variables.css` dark-theme convention): `#ff7a45` → `#ff8f5e`
- Favicon tiles: rounded rect `rx="112"`; light tile `#f9fafb`, dark tile `#1c1c1d` (dark-theme surface — slightly lifted from the `#141414` background for depth).

---

## Dependency Graph

```
Batch 1 (parallel): 1.1, 1.2, 1.3, 1.4, 1.5, 1.6, 1.7  [SVG authoring + independent cleanups — no deps]
Batch 2 (parallel): 2.1, 2.2                            [2.1 deps: 1.3, 1.4 · 2.2 deps: 1.1, 1.2 (same motif)]
Batch 3:            3.1                                 [deps: 2.2 (i18n extract needs the new msg)]
Batch 4:            4.1                                 [final verification — deps: all]
```

---

## Batch 1: SVG authoring + independent cleanups (parallel — 7 implementers)

All tasks in this batch are independent and run simultaneously.

### Task 1.1: Logo mark, light theme
**File:** `app/ui/src/assets/logo-light.svg`
**Test:** none (asset — verified by render smoke-test below)
**Depends:** none

Replace the entire Kanidm fox SVG with:

```svg
<svg width="256" height="256" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg">
  <title>harness-atlas</title>
  <defs>
    <linearGradient id="ha-peak" x1="84" y1="408" x2="428" y2="88" gradientUnits="userSpaceOnUse">
      <stop offset="0" stop-color="#ff6b35"/>
      <stop offset="1" stop-color="#ff7a45"/>
    </linearGradient>
  </defs>
  <g fill="none" stroke="url(#ha-peak)" stroke-width="24" stroke-linecap="round">
    <path d="M256 88 L148 248"/>
    <path d="M256 88 L364 248"/>
    <path d="M148 248 L84 408"/>
    <path d="M148 248 L256 408"/>
    <path d="M364 248 L256 408"/>
    <path d="M364 248 L428 408"/>
  </g>
  <g fill="url(#ha-peak)">
    <circle cx="84" cy="408" r="24"/>
    <circle cx="256" cy="408" r="24"/>
    <circle cx="428" cy="408" r="24"/>
    <circle cx="148" cy="248" r="30"/>
    <circle cx="364" cy="248" r="30"/>
    <circle cx="256" cy="88" r="36"/>
  </g>
</svg>
```

**Verify:**
```bash
cd app/ui/src/assets
grep -i kanidm logo-light.svg && echo "FAIL: kanidm found" || echo "OK"
rsvg-convert -w 64 -h 64 logo-light.svg -o /tmp/ha-logo-check.png && echo "OK: renders"
```
**Commit:** `feat(ui): replace light logo with harness-atlas graph-peak mark`

### Task 1.2: Logo mark, dark theme
**File:** `app/ui/src/assets/logo-dark.svg`
**Test:** none (asset — verified by render smoke-test below)
**Depends:** none

Identical to Task 1.1 except the two gradient stops use the dark-theme-lightened oranges:

```svg
<svg width="256" height="256" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg">
  <title>harness-atlas</title>
  <defs>
    <linearGradient id="ha-peak" x1="84" y1="408" x2="428" y2="88" gradientUnits="userSpaceOnUse">
      <stop offset="0" stop-color="#ff7a45"/>
      <stop offset="1" stop-color="#ff8f5e"/>
    </linearGradient>
  </defs>
  <g fill="none" stroke="url(#ha-peak)" stroke-width="24" stroke-linecap="round">
    <path d="M256 88 L148 248"/>
    <path d="M256 88 L364 248"/>
    <path d="M148 248 L84 408"/>
    <path d="M148 248 L256 408"/>
    <path d="M364 248 L256 408"/>
    <path d="M364 248 L428 408"/>
  </g>
  <g fill="url(#ha-peak)">
    <circle cx="84" cy="408" r="24"/>
    <circle cx="256" cy="408" r="24"/>
    <circle cx="428" cy="408" r="24"/>
    <circle cx="148" cy="248" r="30"/>
    <circle cx="364" cy="248" r="30"/>
    <circle cx="256" cy="88" r="36"/>
  </g>
</svg>
```

**Verify:**
```bash
cd app/ui/src/assets
grep -i kanidm logo-dark.svg && echo "FAIL: kanidm found" || echo "OK"
rsvg-convert -w 64 -h 64 logo-dark.svg -o /tmp/ha-logo-check.png && echo "OK: renders"
```
**Commit:** `feat(ui): replace dark logo with harness-atlas graph-peak mark`

### Task 1.3: Favicon SVG, light theme
**File:** `app/ui/public/favicon-light.svg`
**Test:** none (asset — PNG/ICO regen in Task 2.1 is the real verification)
**Depends:** none

Same motif on a light rounded tile so it reads in browser tabs. **File name must stay exactly `favicon-light.svg`** (FaviconService path template).

```svg
<svg width="512" height="512" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg">
  <title>harness-atlas</title>
  <defs>
    <linearGradient id="ha-peak" x1="84" y1="408" x2="428" y2="88" gradientUnits="userSpaceOnUse">
      <stop offset="0" stop-color="#ff6b35"/>
      <stop offset="1" stop-color="#ff7a45"/>
    </linearGradient>
  </defs>
  <rect width="512" height="512" rx="112" fill="#f9fafb"/>
  <g fill="none" stroke="url(#ha-peak)" stroke-width="24" stroke-linecap="round">
    <path d="M256 88 L148 248"/>
    <path d="M256 88 L364 248"/>
    <path d="M148 248 L84 408"/>
    <path d="M148 248 L256 408"/>
    <path d="M364 248 L256 408"/>
    <path d="M364 248 L428 408"/>
  </g>
  <g fill="url(#ha-peak)">
    <circle cx="84" cy="408" r="24"/>
    <circle cx="256" cy="408" r="24"/>
    <circle cx="428" cy="408" r="24"/>
    <circle cx="148" cy="248" r="30"/>
    <circle cx="364" cy="248" r="30"/>
    <circle cx="256" cy="88" r="36"/>
  </g>
</svg>
```

**Verify:**
```bash
cd app/ui/public
grep -i kanidm favicon-light.svg && echo "FAIL: kanidm found" || echo "OK"
rsvg-convert -w 16 -h 16 favicon-light.svg -o /tmp/ha-fav-check.png && echo "OK: renders at 16px"
```
**Commit:** `feat(ui): replace light favicon with harness-atlas graph-peak tile`

### Task 1.4: Favicon SVG, dark theme
**File:** `app/ui/public/favicon-dark.svg`
**Test:** none (asset — PNG/ICO regen in Task 2.1 is the real verification)
**Depends:** none

Dark tile `#1c1c1d` + dark-variant gradient. **File name must stay exactly `favicon-dark.svg`**.

```svg
<svg width="512" height="512" viewBox="0 0 512 512" xmlns="http://www.w3.org/2000/svg">
  <title>harness-atlas</title>
  <defs>
    <linearGradient id="ha-peak" x1="84" y1="408" x2="428" y2="88" gradientUnits="userSpaceOnUse">
      <stop offset="0" stop-color="#ff7a45"/>
      <stop offset="1" stop-color="#ff8f5e"/>
    </linearGradient>
  </defs>
  <rect width="512" height="512" rx="112" fill="#1c1c1d"/>
  <g fill="none" stroke="url(#ha-peak)" stroke-width="24" stroke-linecap="round">
    <path d="M256 88 L148 248"/>
    <path d="M256 88 L364 248"/>
    <path d="M148 248 L84 408"/>
    <path d="M148 248 L256 408"/>
    <path d="M364 248 L256 408"/>
    <path d="M364 248 L428 408"/>
  </g>
  <g fill="url(#ha-peak)">
    <circle cx="84" cy="408" r="24"/>
    <circle cx="256" cy="408" r="24"/>
    <circle cx="428" cy="408" r="24"/>
    <circle cx="148" cy="248" r="30"/>
    <circle cx="364" cy="248" r="30"/>
    <circle cx="256" cy="88" r="36"/>
  </g>
</svg>
```

**Verify:**
```bash
cd app/ui/public
grep -i kanidm favicon-dark.svg && echo "FAIL: kanidm found" || echo "OK"
rsvg-convert -w 16 -h 16 favicon-dark.svg -o /tmp/ha-fav-check.png && echo "OK: renders at 16px"
```
**Commit:** `feat(ui): replace dark favicon with harness-atlas graph-peak tile`

### Task 1.5: Document the working raster pipeline in the theme README
**File:** `app/ui/src/features/theme/README.md`
**Test:** none (docs)
**Depends:** none

The README's "### 5. Favicon setup (optional)" section documents `inkscape` commands, but inkscape is not installed in this environment. Replace the bash block inside that section (the block starting `# Generate PNG icons from SVG using Inkscape` and ending with the two `convert ... favicon-dark.ico` lines) with the pipeline actually used by Task 2.1:

```bash
# Generate PNG icons from SVG using rsvg-convert (librsvg).
# Run from app/ui/public/.
for t in light dark; do
  rsvg-convert -w 180 -h 180 "favicon-$t.svg" -o "favicons/apple-$t.png"
  rsvg-convert -w 192 -h 192 "favicon-$t.svg" -o "favicons/192-$t.png"
  rsvg-convert -w 512 -h 512 "favicon-$t.svg" -o "favicons/512-$t.png"
  rsvg-convert -w 32  -h 32  "favicon-$t.svg" -o "favicons/32-$t.png"
done

# Generate ICO files from the 32px PNGs using ImageMagick
magick favicons/32-light.png favicon-light.ico
magick favicons/32-dark.png favicon-dark.ico
```

Everything else in the README stays as-is.

**Verify:** `grep -c inkscape app/ui/src/features/theme/README.md` → `0`
**Commit:** `docs(ui): document rsvg-convert favicon raster pipeline`

### Task 1.6: Drop scaffold provenance from build.rs comment
**File:** `app/build.rs`
**Test:** none (comment-only change)
**Depends:** none

Replace lines 3–6:

```rust
// Compile-time frontend build. Runs before the crate compiles so that
// rust-embed (frontend_assets.rs) has a fresh ui/dist to embed in release
// builds. Ported from kanidm-admin/app/build.rs minus the kanidm client
// version emission.
```

with:

```rust
// Compile-time frontend build. Runs before the crate compiles so that
// rust-embed (frontend_assets.rs) has a fresh ui/dist to embed in release
// builds.
```

No code changes — the rest of the file is untouched.

**Verify:** `grep -i kanidm app/build.rs ; echo "exit=$? (want 1)"`
**Commit:** `chore(app): drop scaffold provenance from build.rs comment`

### Task 1.7: Neutralize localization README examples
**File:** `app/ui/src/features/localization/README.md`
**Test:** none (docs)
**Depends:** none

Two edits:

1. Line 33, inside the "Wrap strings in msg()" example:
   - Before: `` return html`<h1>${msg('Welcome to Kanidm')}</h1>`; ``
   - After: `` return html`<h1>${msg('Welcome to harness-atlas')}</h1>`; ``

2. Lines 86–89, the XLIFF example block:
   - Before:
     ```xml
     <trans-unit id="s8a4d6da58d9acb76">
       <source>Welcome to Kanidm</source>
       <target>Добро пожаловать в Kanidm</target>
     </trans-unit>
     ```
   - After (keep the illustrative id as-is; it is example output, not a live key):
     ```xml
     <trans-unit id="s8a4d6da58d9acb76">
       <source>Welcome to harness-atlas</source>
       <target>Добро пожаловать в harness-atlas</target>
     </trans-unit>
     ```

**Verify:** `grep -i kanidm app/ui/src/features/localization/README.md ; echo "exit=$? (want 1)"`
**Commit:** `docs(ui): neutralize localization README examples`

---

## Batch 2: Raster regeneration + header (parallel — 2 implementers)

### Task 2.1: Regenerate the 8 PNGs and 2 ICOs from the new favicon SVGs
**Files (one command sequence producing 10 binary artifacts — splitting a single regen run into per-file tasks is meaningless, so this is deliberately one task):**
`app/ui/public/favicons/{apple,192,512,32}-{light,dark}.png`, `app/ui/public/favicon-light.ico`, `app/ui/public/favicon-dark.ico`
**Test:** none (binary build-time artifacts)
**Depends:** 1.3, 1.4 (rasterizes the new favicon SVGs)

```bash
cd app/ui/public
for t in light dark; do
  rsvg-convert -w 180 -h 180 "favicon-$t.svg" -o "favicons/apple-$t.png"
  rsvg-convert -w 192 -h 192 "favicon-$t.svg" -o "favicons/192-$t.png"
  rsvg-convert -w 512 -h 512 "favicon-$t.svg" -o "favicons/512-$t.png"
  rsvg-convert -w 32  -h 32  "favicon-$t.svg" -o "favicons/32-$t.png"
done
magick favicons/32-light.png favicon-light.ico
magick favicons/32-dark.png favicon-dark.ico
```

Notes:
- `rsvg-convert` 2.63.4 and `magick` (IM 7.1.2) are installed at `/usr/bin` (verified). If either were missing, fall back to `convert` (IM 6/7 compat shim) for the ICO step; any local rasterizer is acceptable for these build-time artifacts.
- The 32px PNGs are generated too (the old README omitted them, but `favicons/32-*.png` are checked-in artifacts and the ICO sources).
- ICOs stay single-image 32px, matching the previously documented pipeline.

**Verify:**
```bash
cd app/ui/public
magick identify favicon-light.ico favicon-dark.ico            # expect 32x32 each
magick identify favicons/apple-light.png favicons/512-dark.png # expect 180x180 / 512x512
ls -la favicons/ | grep -c png                                 # expect 8
```
**Commit:** `feat(ui): regenerate favicon PNG/ICO rasters from harness-atlas SVGs`

### Task 2.2: Header — inline logo mark replaces text label
**File:** `app/ui/src/app-component.ts`
**Test:** none — the project has no Lit component-test infra (no @open-wc/happy-dom in devDeps); verification is `tsc` via build + grep + manual DOM checks, consistent with the design's testing strategy
**Depends:** 1.1, 1.2 (must reuse the settled graph-peak motif geometry)

Replace the ENTIRE file with (changes: `.brand` anchor now contains an inline SVG mark; `aria-label` via `msg()`; `.brand` styles rewritten for an SVG child; `void msg;` removed because `msg` is now really used — the other two `void` refs stay):

```typescript
import { LitElement, css, html } from 'lit';
import { customElement } from 'lit/decorators.js';
import { Router } from '@lit-labs/router';
import { msg } from '@lit/localize';
import { localizationService } from '@/features/localization';
import { ThemeToggler } from '@/features/theme';
import { LocaleSwitcher } from '@/features/localization';
import { registerRouter } from '@/shared/services/router.service';

// Route targets.
import '@/pages/projects-page';
import '@/pages/atlas-page';
import '@/features/notifications/components/toast-container';

@customElement('app-component')
export class AppComponent extends LitElement {
  constructor() {
    super();
    localizationService.init();
    registerRouter(this._router);
  }

  private _router = new Router(this, [
    {
      path: '/',
      render: () => html`<projects-page></projects-page>`,
    },
    {
      path: '/atlas/:projectId',
      render: ({ projectId }) =>
        html`<atlas-page .projectId=${projectId ?? ''}></atlas-page>`,
    },
  ]);

  render() {
    // Re-rendered on every navigation; announce the current path to
    // route-aware components (e.g. sidebar active state).
    window.dispatchEvent(new CustomEvent('route-changed'));
    return html`
      <header class="app-header">
        <a class="brand" href="/" aria-label=${msg('harness-atlas — home')}>
          <svg viewBox="0 0 512 512" aria-hidden="true">
            <g class="brand-edges">
              <path d="M256 88 L148 248"></path>
              <path d="M256 88 L364 248"></path>
              <path d="M148 248 L84 408"></path>
              <path d="M148 248 L256 408"></path>
              <path d="M364 248 L256 408"></path>
              <path d="M364 248 L428 408"></path>
            </g>
            <g class="brand-nodes">
              <circle cx="84" cy="408" r="24"></circle>
              <circle cx="256" cy="408" r="24"></circle>
              <circle cx="428" cy="408" r="24"></circle>
              <circle cx="148" cy="248" r="30"></circle>
              <circle cx="364" cy="248" r="30"></circle>
              <circle cx="256" cy="88" r="36"></circle>
            </g>
          </svg>
        </a>
        <div class="header-controls">
          <theme-toggler></theme-toggler>
          <locale-switcher></locale-switcher>
        </div>
      </header>
      <main>${this._router.outlet()}</main>
    `;
  }

  static styles = css`
    :host {
      display: flex;
      flex-direction: column;
      height: 100vh;
      height: 100dvh;
    }

    header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 0.75rem 1.25rem;
      border-bottom: 1px solid var(--color-border, #2a2a2a);
    }

    .brand {
      display: inline-flex;
      align-items: center;
    }

    .brand svg {
      display: block;
      height: 30px;
      width: auto;
    }

    /* Graph-peak mark: edges under nodes, brand orange that follows the
       active theme via the shared CSS custom properties (custom properties
       inherit through the shadow boundary from theme-variables.css). */
    .brand-edges {
      stroke: var(--theme-color-primary, #ff6b35);
      stroke-width: 24;
      stroke-linecap: round;
      fill: none;
    }

    .brand-nodes {
      fill: var(--theme-color-primary, #ff6b35);
    }

    .header-controls {
      display: flex;
      align-items: center;
      gap: 0.5rem;
    }

    main {
      flex: 1;
      min-height: 0;
      overflow: auto;
      padding: 1.25rem;
    }
  `;
}

declare global {
  interface HTMLElementTagNameMap {
    'app-component': AppComponent;
  }
}

// Referenced so tree-shaking keeps the side-effect imports of the
// toggler/switcher custom elements alive.
void ThemeToggler;
void LocaleSwitcher;
```

Implementation decisions (design gaps filled):
- **Inline SVG over `<img>`**: no extra request, and the mark is colored with `var(--theme-color-primary)` so it re-themes automatically on theme toggle (custom properties pierce shadow DOM). The header uses the flat brand orange instead of the asset gradient — at 30px the gradient is invisible and flat `var()` coloring avoids gradient-id collisions inside shadow DOM.
- **`aria-label` via `msg()`**: the project localizes every user-facing string (even "Toggle panel"), and adding one string is cheap — `bun run i18n:extract` + one `<target>` (Task 3.1). Untranslated fallback is the English source, so this task builds green on its own.
- **`aria-hidden="true"` on the svg**: the anchor's `aria-label` is the accessible name; the graphic must not be announced twice.
- **Explicit `</path>`/`</circle>` close tags**: avoids Lit dev-mode self-closing-tag warnings for non-void elements.
- **`href="/"` kept**: click navigates home via the Lit router (route `/` → projects-page).

**Verify:**
```bash
cd app/ui
bun run build
grep -i kanidm src/app-component.ts ; echo "exit=$? (want 1)"
grep -c 'class="brand"' src/app-component.ts   # expect 1
```
**Commit:** `feat(ui): replace header text brand with inline harness-atlas mark`

---

## Batch 3: Localization for the new aria-label

### Task 3.1: Add Russian translation for the brand aria-label
**File:** `app/ui/xliff/ru.xlf`
**Test:** none (i18n data — verified by build)
**Depends:** 2.2 (the `msg('harness-atlas — home')` call must exist for extract to pick it up)

```bash
cd app/ui
bun run i18n:extract
```

`lit-localize extract` merges the new message into `xliff/ru.xlf` (existing translations are preserved). Then open `xliff/ru.xlf`, find the new trans-unit — the one whose `<source>` is `harness-atlas — home` (its `id` is a generated hash, e.g. `<trans-unit id="sXXXXXXXXXXXXXXXX">`) — and add the `<target>` element:

```xml
<trans-unit id="sXXXXXXXXXXXXXXXX">
  <source>harness-atlas — home</source>
  <target>harness-atlas — главная</target>
</trans-unit>
```

("harness-atlas" stays untranslated — it is the product name, matching how ru.xlf already treats product strings.)

**Verify:**
```bash
cd app/ui
grep -A1 '<source>harness-atlas — home</source>' xliff/ru.xlf   # target line present
bun run build                                                    # i18n:build + tsc + vite all green
```
**Commit:** `i18n(ui): translate header brand aria-label to Russian`

---

## Batch 4: Final verification

### Task 4.1: Build, dist check, grep sweep, tests
**File:** none (verification only — no commit)
**Depends:** 1.1–3.1 (all)

```bash
cd app/ui

# 1. Full frontend build (i18n:build + tsc + vite)
bun run build

# 2. dist/ contains the new favicons (Vite copies public/ verbatim)
ls dist/favicon-light.svg dist/favicon-dark.svg dist/favicon-light.ico dist/favicon-dark.ico
ls dist/favicons/apple-light.png dist/favicons/apple-dark.png
ls dist/favicons/192-light.png dist/favicons/192-dark.png
ls dist/favicons/512-light.png dist/favicons/512-dark.png
ls dist/favicons/32-light.png dist/favicons/32-dark.png

# 3. Unit tests still pass
bun test

# 4. Grep sweep: zero case-insensitive kanidm matches in app/
#    (grep exits 1 on zero matches, so invert it)
! grep -ri kanidm ../app
```

Expected: every `ls` succeeds, `bun test` passes all existing suites, and the inverted grep succeeds (exit 0). Historical mentions in `docs/MVP-PLAN.md` and `openspec/changes/**` are outside `app/` and intentionally left alone.

**Manual checklist (design's testing strategy — needs a running browser, not automatable here):**
- Header shows the logo mark, no text label; clicking it lands on `/`
- Theme toggle swaps favicons: inspect `<link id="icon-svg">` href flips between `/favicon-light.svg` and `/favicon-dark.svg`, and the tab icon changes
- Favicon legibility at 16px and 32px (tab + bookmark bar)

**Commit:** none (verification gate)

---

## Out of scope / explicitly unchanged

- `app/ui/public/manifest.webmanifest`, `app/ui/index.html` — already branded `harness-atlas`
- `app/ui/src/features/theme/services/favicon.service.ts` — path templates untouched
- `app/ui/dist/` — build output (rust-embed); regenerated by `bun run build`, never hand-edited
- `docs/MVP-PLAN.md`, `openspec/**` — historical scaffold-provenance docs, allowed to keep mentioning kanidm-admin
- No Dockerfile/build.rs logic changes — both `public/` and `src/assets/` are already embedded via rust-embed
