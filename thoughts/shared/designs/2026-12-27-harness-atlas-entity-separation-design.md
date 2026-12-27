---
date: 2026-12-27
topic: "harness-atlas: separate plugin (project) and platform entities end-to-end"
status: draft
---

# Problem Statement

harness-atlas manages two business entities: plugin projects ("Projects" in the UI) and platforms ("Platforms" in the UI, called "hosts" in code). The backend models them as ONE entity: a single `projects` table with a `flavor` column (`'plugin' | 'host'`, migration `0011_project_flavor_host.sql`) and a self-referencing `host_project_id` designation. `GET /api/projects` is the only list endpoint and returns both flavors; no route accepts a flavor filter. Consequences:

- The project-settings platform picker is populated from the unfiltered list (the frontend filters only the project's own name), so it offers plugins as platforms.
- Nothing validates that a designation targets a platform: compat has a legacy "same project" fallback, rescan runs on any project, import dispatches on flavor inside the job instead of at the API layer.
- The frontend keeps one `ProjectsController` collection with flavor getters; components share one entity model (`ProjectView` with `flavor`).
- Naming is split-brained: the UI says "platform" everywhere, the code says `host`.

The user requires a hard boundary: two distinct entities with separate endpoints, storage, and per-entity components on both backend and frontend.

# Constraints

- UI labels stay "Projects"/"Platforms"; the word "Plugin" must not appear in user-visible labels (established convention).
- Existing data must survive a one-way schema migration (v12 → v13); ids must be preserved so designations and surfaces stay valid.
- Internal tool, single consumer: a clean API break is allowed; no API versioning.
- Stack: Rust/Axum/SQLite backend (`app/src`), Lit 3 + Bun frontend (`app/ui`), SPA embedded via rust-embed. Gates: `just test` (cargo), `just check` for backend-only iterations (`APP_SKIP_FRONTEND_BUILD=1`); frontend tests via bun.
- The repo uses OpenSpec (`openspec/`): the change must ship proposal/design/tasks plus delta specs for the affected specs (`project-store`, `project-import`) before implementation.
- No commits unless the user asks; no push. All file contents in English.

# Approach

Chosen: full structural split — two tables, two route groups, `flavor` deleted, cross-references enforced by schema and route scope.

Rejected alternatives:

- Flavor-filtered single entity (`GET /api/projects?flavor=host`): smallest diff, but keeps the role model; designation validation stays soft and every future feature must remember to filter.
- Two tables behind one generic handler layer: storage splits but the code re-merges the entities; violates the per-entity component requirement.

# Architecture

Entity identity comes from the table and the route, not from a field:

- `projects` table = plugin entity only. New `platforms` table = platform entity (rows migrated from `projects` where `flavor='host'`, ids preserved).
- Designation: `projects.platform_id` FK → `platforms(id)` `ON DELETE SET NULL`, replacing `flavor` + `host_project_id`.
- Surfaces: `host_surfaces` (keyed by project NAME, with dead columns) → new `platform_surfaces` keyed by `platform_id`. This fixes the latent rename-orphan bug (a project rename today orphans its surfaces) and drops dead columns (`sdk_range` is always written NULL; `config_json`/`conditional_json`/`browser_json` are always written `'[]'`).
- Route roots: `/api/projects` (plugins) and `/api/platforms` (platforms). Entity-scoped operations live under their root only: `rescan` exists solely under `/api/platforms/{name}`, imports exist under both roots and the route alone determines the pipeline (version scan vs surface scan), so jobs stop reading flavor from a row.
- Compat: explicit `platform` query param → project designation; the legacy same-project fallback is removed. The `/compat/hosts` route and the `hostProject` query param are renamed to platform terms.
- Codebase-wide rename `host` → `platform` (API fields, structs, handlers, store ops, analyzer crate, frontend identifiers) so vocabulary matches the UI. Mechanical, test-covered.
- Shared infra untouched: `/api/health`, `/api/kinds`, `/api/jobs/*`, `/api/git-refs`, global defaults settings.
- No PATCH for platforms (nothing to edit today; YAGNI — revisit if platform rename is ever needed).

# Components

Backend (`app/src`):

- `store/migrations/0013_*.sql` + `LATEST_SCHEMA_VERSION = 13`: create `platforms`; move host rows with ids preserved; add `projects.platform_id`, copy from `host_project_id`, delete host rows; rebuild `projects` without `flavor`/`host_project_id`; create `platform_surfaces` re-keyed from `host_surfaces` by resolving name → platform id; drop `host_surfaces`.
- `store/ops.rs`: delete `ProjectFlavor`; `Project` loses flavor/host fields, gains `platform_id`; new `Platform` row type; per-entity ops: list/create per entity, `set_project_platform` (validated against `platforms`), `delete_platform` (clears designations via FK, removes trees), platform-surface upsert/list keyed by id.
- `api/projects.rs`: GET list (plugins only, no flavor field in JSON), POST create `{name}`, PATCH `{platform?: string|null}` (absent = keep, null = clear; unknown platform → 404 `unknown_platform`), DELETE.
- `api/platforms.rs` (new): GET list, POST create `{name}`, DELETE, POST `{name}/rescan` (moved from `api/rescan.rs`; the project rescan route disappears).
- `api/compat.rs`: query param `hostProject` → `platform`; response fields renamed; same-project fallback removed; the hosts-info route renamed to platform terms returning `{sdkRange, platform, tags, suggestedTag}`.
- `api/jobs.rs` + `importer/jobs.rs`: import routes under both roots; the job carries its entity kind from the route; `detect_scan_store` dispatches on that instead of reading `project_row.flavor`.
- JSON contract: project `{id, name, createdAt, platform: string|null}`; platform `{id, name, createdAt}`.

Frontend (`app/ui/src`):

- `shared/services/atlas-api.ts`: per-entity sections/modules (projects / platforms / shared jobs+kinds+settings); `listPlatforms`, `createPlatform`, `deletePlatform`, `rescanPlatform`; project functions lose flavor params; compat functions renamed.
- `shared/types/atlas.ts`: `ProjectFlavor` deleted; `ProjectView {id, name, createdAt, platform}`; new `PlatformView {id, name, createdAt}`; compat view renamed with a `platform` field.
- Controllers: split `projects.controller.ts` into `ProjectsController` (plugin entity) and `PlatformsController` (platform entity), each with its own collection loaded from its own endpoint; no flavor getters.
- `pages/projects-page.ts`: composes both controllers; the project-settings picker reads `PlatformsController.platforms` (platforms only — the reported bug becomes structurally impossible); the "None (same project)" option becomes "None" (no designation); the platform-settings modal calls the platforms rescan; import wiring passes an entity instead of `fixedFlavor`.
- `features/import/import-dialog.ts`: `fixedFlavor` → entity prop; the entity select offers "Project (scan versions)" / "Platform (store platform surfaces)" (drops the "Plugin" word); heading "Add platform" for the platform entity.
- `features/versions/components/compat-panel.ts`: renamed API + fields; structured reason `no_host_project` → `no_platform`.
- Shared by design (presentational only): `pages/projects/projects-layout.ts`, `projects-grid.ts`, `projects-sidebar.ts` + styles — props become `projects`/`platforms`; no flavor logic remains anywhere.
- Localization (`app/ui/xliff/ru.xlf` + message sources): update renamed strings; fix the mistranslated "Rescan versions" target («Проверить версии» → «Пересканировать версии»).

# Data Flow

- Platforms list: `GET /api/platforms` → `PlatformsController.platforms` → the layout "Platforms" section AND the project-settings picker.
- Designation: picker submit → `PATCH /api/projects/{name} {platform}` → FK-validated → grid card shows "Platform: X"; compat resolution uses it.
- Add project: `POST /api/projects`, then `POST /api/projects/{name}/imports/archive|git` → version pipeline (adapter scan → `versions` row). Add platform: `POST /api/platforms`, then `POST /api/platforms/{name}/imports/...` → surface pipeline (host surface scan → `platform_surfaces` row). The route alone picks the pipeline.
- Compat: compat-panel → platform-info endpoint (designated platform's tags) → `GET /api/projects/{name}/compat?platform=...` → analyzer verdicts.
- Rescan: platform settings → `POST /api/platforms/{name}/rescan` → re-scan every stored surface.

# Error Handling

- Route-scoped 404s: `unknown_project` (name not in `projects`), `unknown_platform` (name not in `platforms`) — a platform name under a project route 404s and vice versa; no cross-entity leakage.
- Designation to a non-existent platform → 404 `unknown_platform` (keeps the existing designation-handler NotFound style).
- Compat without designation → structured reason `no_platform` (renamed); the frontend maps it to the existing quiet branch.
- Import failures keep their current per-job reasons, now scoped by entity route.
- Migration is one-way; the store keeps refusing downgrades above the new `LATEST_SCHEMA_VERSION`.

# Testing Strategy

- Backend: inline route/store tests (MockStore + tower oneshot) extended — list isolation per entity; create without flavor; designation validation (unknown platform, null clears, absent keeps); rescan only on platforms; import dispatch per route (project route stores a version, platform route stores a surface); compat without the same-project fallback; a migration test seeding a v12 database with host rows + designation + name-keyed surfaces, then asserting post-migration tables, preserved ids, re-pointed designations, id-keyed surfaces.
- Frontend (bun): picker options built from platforms only; per-controller load/create/delete; import dialog entity select; compat reason mapping; existing suites (~665 tests) updated to the new model.
- Full gate: `just test`; backend-only iterations: `just check`.

# Open Questions

- Exact compat route naming (`compat/platform` vs `compat/platforms`) — planner's choice; only the host→platform rename is mandated.
- Platform creation currently seeds display/colour settings via the shared create path; platforms likely never fetch them (settings routes are project-scoped) — default to NOT seeding for platforms unless the atlas page proves it fetches settings for platform names.
- Grid cards navigate both entities to `/atlas/{name}`; whether the atlas page meaningfully renders platform entities is unverified — out of scope, flagged for a follow-up change.
- Dead-column removal in `platform_surfaces` is included; the executor must grep-verify no readers before dropping.
- OpenSpec change id and delta layout follow the repo's existing conventions (`openspec/changes/<id>/` with proposal/design/tasks + deltas for `project-store`, `project-import`).
