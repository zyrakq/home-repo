# Harness Atlas Compat Panel — Single-Version Visibility — Implementation Plan

**Goal:** Show the compat panel for a single active version (not only in
two-version compare mode) by rewiring the page gate to a derived
"focus version" on the controller.

**Design:** `thoughts/shared/designs/2026-12-26-harness-atlas-compat-single-version-design.md`
(validated; pure UI rewiring — no new services, types, or endpoints).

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

- `app/src/api/compat.rs` — no changes.
- `crates/analyzer` — no changes.
- `app/ui/src/features/versions/components/compat-panel.ts` component logic —
  doc-comment fix only (Task 3); no behavior change.
- Any git push, any commit outside the harness-atlas repo.
- New endpoints, types, or services.

---

## Task 1: Controller — derived compat focus version

**Files:**
- `app/ui/src/pages/atlas.controller.ts`
- `app/ui/src/pages/atlas.controller.test.ts`

### Change 1 — `app/ui/src/pages/atlas.controller.ts`

Insert directly below the `compareB` field declaration (line 202):

```ts
  /** The version the compat panel checks: the newer compare side
      while both sides are designated, otherwise the active version
      (null before a version is loaded). */
  get compatFocusVersion(): string | null {
    if (
      this.compareActive &&
      this.compareA !== null &&
      this.compareB !== null
    ) {
      return this.compareB;
    }
    return this.activeVersion;
  }
```

No other controller change. `activeVersion` is `null` before `init`/`setVersion`
resolves, so the getter is `null` exactly when nothing is in focus.

### Change 2 — `app/ui/src/pages/atlas.controller.test.ts`

Add inside the existing `describe('compare mode', ...)` block (after the
`toggling again exits compare mode and clears all state` test, ~line 1517).
Uses the file's existing `makeDeps()` / `makeHost()` helpers and `flush()`:

```ts
  test('the compat focus version follows the active version', async () => {
    const deps = makeDeps();
    const controller = new AtlasController(makeHost(), deps);

    expect(controller.compatFocusVersion).toBeNull();

    await controller.init('proj');
    expect(controller.compatFocusVersion).toBe('v0.1.0');
  });

  test('the compat focus version prefers the newer compare side', async () => {
    const deps = makeDeps();
    const controller = new AtlasController(makeHost(), deps);
    await controller.init('proj');
    controller.toggleCompare();

    expect(controller.compatFocusVersion).toBe('v0.1.0');

    controller.setCompareVersion('v0.1.0');
    expect(controller.compatFocusVersion).toBe('v0.1.0');

    controller.setCompareVersion('v0.2.0');
    expect(controller.compatFocusVersion).toBe('v0.2.0');
  });

  test('exiting compare mode restores the active focus version', async () => {
    const deps = makeDeps();
    const controller = new AtlasController(makeHost(), deps);
    await controller.init('proj');
    controller.toggleCompare();
    controller.setCompareVersion('v0.1.0');
    controller.setCompareVersion('v0.2.0');
    await flush();

    controller.toggleCompare();

    expect(controller.compatFocusVersion).toBe('v0.1.0');
  });
```

Note: `setCompareVersion` does not validate labels against the version list
(verified in the controller source), so `'v0.2.0'` works with the two-version
fixture. `init` sets `activeVersion` to `versions[0]` (`'v0.1.0'`).

### Verify

```sh
cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui
bun test src/pages/atlas.controller.test.ts
bun run build
```

### Commit

```
feat(ui): expose the derived compat focus version

Added a compatFocusVersion getter to AtlasController that returns
the newer compare side while both sides are designated and the
active version otherwise.

The compat panel needs one version to check regardless of compare
mode, so the derivation lives in the controller next to the
compare state it reads.
```

---

## Task 2: Page — gate the compat panel on the focus version

**Files:**
- `app/ui/src/pages/atlas-page.ts`
- `app/ui/src/pages/atlas-page.test.ts`

Depends on Task 1 (`compatFocusVersion` getter).

### Change 1 — `app/ui/src/pages/atlas-page.ts`

Replace the `showCompat` getter and its doc comment (lines 89–99):

```ts
  /** True while a focus version exists for the compat panel — the
      active version normally, the newer compare side while both
      compare sides are designated. */
  private get showCompat(): boolean {
    return this.controller.compatFocusVersion !== null;
  }
```

Replace the `renderCompatPanel` body and its doc comment (lines 101–118):

```ts
  /** The compat panel below the canvas, shown whenever a focus
      version exists; the panel fetches its own hosts and report. */
  private renderCompatPanel(state: AtlasController): TemplateResult | typeof nothing {
    const focus = state.compatFocusVersion;
    if (focus === null) {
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

Update the CSS comment above `.layout.with-compat` (lines 677–678) to:

```css
    /* While a focus version exists (the active version, or the newer
       compare side in compare mode), the compat panel takes its own
       row between the canvas and the timeline. */
```

No CSS rule changes: line 152 (`${this.showCompat ? 'with-compat' : ''}`)
already follows the getter, and the `.with-compat` / `.compat` rules are
unchanged.

### Change 2 — `app/ui/src/pages/atlas-page.test.ts`

The file has NO existing compat tests (the design's premise that
"tests currently assert compare-gated rendering" is stale — grep for
`compat|compare-toggle|compare-pick|compareActive` returns zero matches).
Add these as NEW tests. The mocked `getCompat`/`getCompatHosts` reject with
`new Error('not mocked')` (lines 82–84); that is fine here — the panel catches
fetch failures internally (its `hosts` state is null "after a fatal error"),
and these tests only assert panel presence and the bound version, so the
rejecting mocks stay untouched.

Add at the top, with the other type imports:

```ts
import type { AtlasController } from './atlas.controller';
```

Add a small helper next to the other helpers (before the first describe):

```ts
const controllerOf = (page: unknown): AtlasController =>
  (page as { controller: AtlasController }).controller;
```

Add a new describe block at the end of the file:

```ts
describe('compat panel', () => {
  test('shows the compat panel for the active version', async () => {
    const page = await makePage();
    await settle(page);

    const panel = page.shadowRoot?.querySelector('compat-panel');
    expect(panel).not.toBeNull();
    expect(panel?.version).toBe('v0.1.0');
  });

  test('the compat panel checks the newer compare side', async () => {
    const page = await makePage();
    await settle(page);
    const controller = controllerOf(page);

    controller.toggleCompare();
    controller.setCompareVersion('v0.1.0');
    controller.setCompareVersion('v0.2.0');
    await settle(page);

    const panel = page.shadowRoot?.querySelector('compat-panel');
    expect(panel).not.toBeNull();
    expect(panel?.version).toBe('v0.2.0');
  });

  test('exiting compare mode returns the panel to the active version', async () => {
    const page = await makePage();
    await settle(page);
    const controller = controllerOf(page);

    controller.toggleCompare();
    controller.setCompareVersion('v0.1.0');
    controller.setCompareVersion('v0.2.0');
    await settle(page);
    controller.toggleCompare();
    await settle(page);

    const panel = page.shadowRoot?.querySelector('compat-panel');
    expect(panel).not.toBeNull();
    expect(panel?.version).toBe('v0.1.0');
  });
});
```

Notes for the implementer:
- `makePage()` appends the page with `projectId = 'proj'`; `settle(page)`
  flushes Lit renders and pending promises — both already exist in the file.
- The controller is reached via the page instance (`page.controller`), the
  file's established pattern; driving it directly avoids depending on the
  timeline component's event wiring.
- The first test fails before the `atlas-page.ts` change (panel absent with
  compare off) and passes after — that is the TDD anchor for this task.
- The `getDiff` mock rejects during the compare-side test; the controller
  lands that in `diffError`, which does not affect the panel gate.

### Verify

```sh
cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui
bun test src/pages/atlas-page.test.ts
bun test
bun run build
```

### Commit

```
feat(ui): show the compat panel for one version

Rewired the atlas page compat gate to the controller's derived
focus version: the panel now renders for the active version with
compare mode off, still checks the newer side in compare mode, and
stays hidden before a version exists. Added page tests covering
all three states.

The panel is useful for a single version too, and the page should
not duplicate the focus-version rule the controller already owns.
```

---

## Task 3: Compat panel — doc-comment fix only

**Files:**
- `app/ui/src/features/versions/components/compat-panel.ts`

Depends on Task 2 (comment becomes true only after the page passes the
derived focus version).

### Change — `app/ui/src/features/versions/components/compat-panel.ts`

Line 76, replace:

```ts
  /** Plugin version label to check (the newer compare side). */
```

with:

```ts
  /** Plugin version label to check (the derived focus version). */
```

No logic, property, or template change anywhere in the file.

### Verify

```sh
cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui
bun test
bun run build
```

### Commit

```
docs(ui): correct the compat panel version comment

Updated the version property doc comment in compat-panel.ts to
describe the prop as the derived focus version instead of the
newer compare side.

The panel now receives the active version outside compare mode,
so the comment must not claim it is always a compare side.
```

---

## Task 4: Final verification (no commit)

Depends on Tasks 1–3.

```sh
cd collection/project-stack-collection/stacks/tools/harness-atlas/app/ui
bun test                 # full suite green
bun run build            # i18n + tsc + vite green
cd ..
git status --porcelain   # must be empty (all three commits landed)
git log --oneline -3     # the three task commits, nothing else
```

If anything is dirty or red, fix it in the owning task's file(s) and amend
that task's commit — never create a fixup commit outside the plan's scope.

---

## Risks spotted in source (for the implementer)

- `atlas-page.test.ts` has no existing compat tests; the design's claim that
  tests "currently assert compare-gated rendering" is stale. Task 2 adds new
  tests rather than updating existing ones.
- The `getCompat`/`getCompatHosts` mocks in `atlas-page.test.ts` reject with
  `not mocked`. The panel catches fetch failures internally, so the new tests
  keep the rejecting mocks and assert only panel presence and `.version`.
- `settle(page)` must run after every direct controller mutation in the page
  tests; Lit re-renders asynchronously.
- The panel renders a "Designate a host project to check compatibility."
  hint when no host is designated — with the gate relaxed, users will now see
  this hint on the active version. That is the design's intended side benefit,
  not a bug.
