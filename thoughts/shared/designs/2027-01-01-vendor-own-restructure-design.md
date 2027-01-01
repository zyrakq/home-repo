---
date: 2027-01-01
topic: "agent-stack-collection: vendor/own restructure"
status: validated
---

# Problem Statement

The collection currently uses a two-layer model (`upstream/` clone, `extracted/*`
layer-1 git repos, `own/*` layer-2 forks, `plugins/*` parked plugin repos,
`analysis/` at collection root). Problems:

- The vendored material is spread across `upstream/` and `extracted/` with no
  per-version grouping: there is exactly one implicit version (the `SYNCED`
  commit) and no way to keep several upstream versions side by side.
- Analysis notes (`analysis/micode/`) live at the collection root, detached
  from the version they describe.
- The layer-1/layer-2 naming and the git-merge-based sync add machinery without
  preserving multiple versions.

The user wants a vendor/own split: every vendored plugin version becomes one
self-contained folder holding the source clone, the extraction snapshot, and
that version's analysis notes; our own material is split into borrowable block
packages (`own/blocks/`) and plugins (`own/plugins/<name>`).

# Constraints

User requirements (binding for this design):

- Everything is split into `vendor` and `own`.
- `vendor/<plugin>/<version>/source` holds the specific repo version; these
  source dirs are gitignored.
- `vendor/<plugin>/<version>/blocks` is the snapshot of what we managed to
  extract from that version; nothing is ever borrowed from it.
- Analysis notes live inside the version they relate to.
- `own/blocks` holds the blocks we borrow from; plugins live in
  `own/plugins/<name>`.
- Current micode is designated **v0.10.0** (v0.10.0-era content, edited for
  OpenCode v2 support).
- `upstreams.csv` becomes `vendor.csv`.
- Add `.opencode/` analogous to home-repo's, with a `global-plugins` symlink,
  so parked plugins can be returned to service.

Home-repo rules (binding):

- NEVER delete a git repository without the user's explicit permission.
  Moves are `mv`, never clone-then-delete.
- File contents in English. Chat in the user's language.
- Nothing in this collection may be loaded as an OpenCode plugin except
  through `.opencode/global-plugins` (symlink to the real global plugin dir).

Template mechanics stay unchanged: nunjucks block templates (`frontmatter`,
`environment`, `purpose`, `rules`, `body`, plus nested `description`, `model`,
`permissions`, `rules_extra`), in-place edits in own packages,
`@override`/`@extension` markers, generated `DIFF.md`, plugins `{% extends %}`
own templates only.

# Approach

Chosen: **per-version vendor folders with tracked block snapshots + own repos
kept as git repositories.**

- `vendor/<plugin>/<version>/blocks/` is plain tracked content in the
  collection repo (no nested `.git`). This follows from "only `source` goes
  into .gitignore" and adds a concrete benefit: `git diff` between two version
  dirs in the collection repo is the sync review material.
- `own/blocks/*` and `own/plugins/*` remain independent git repos (remotes,
  tags, history), gitignored in the collection — same as today, new locations.
- The old `extracted/*` repos move to `archive/extracted/` (gitignored), not
  deleted: deletion needs the user's explicit permission. They are redundant
  after migration (content tracked in vendor blocks; fork history lives in
  `own/blocks/agent-recon-base`) and can be deleted on the user's word.
- `SYNCED` is dropped: its role (which upstream commit is current) is now
  played by `vendor.csv`'s `ref` column plus the ordered version directories.

Alternatives rejected:

- *Blocks as git repos under vendor, gitignored like today* — contradicts
  "only source is gitignored", keeps zombie repositories, loses
  collection-git diffing between versions.
- *Analysis at the collection root with per-version subdirs* — the user
  explicitly wants notes inside the version folder.
- *Committing vendor blocks as gitlinks (nested repos)* — bad practice,
  opaque diffs.
- *Renaming packages (e.g. `agent-recon-base` → `recon`)* — churn against
  GitHub remotes and existing references for zero structural gain. Names stay.

# Architecture

Target tree:

```
agent-stack-collection/
├── .git/                          # collection repo (registries, docs, vendor blocks+analysis)
├── .gitignore
├── .opencode/
│   └── global-plugins -> /home/archuser/.config/opencode/plugins   # symlink, tracked
├── AGENTS.md                      # rewritten for the new model
├── README.md                      # rewritten
├── vendor.csv                     # name;version;url;ref — one row per vendored version
├── packages.csv                   # path;url;derived-from — our repos only
├── vendor/
│   └── micode/
│       └── v0.10.0/
│           ├── source/            # current upstream/micode clone @ ca3e181 (gitignored)
│           ├── blocks/            # tracked extraction snapshot
│           │   ├── micode-recon-base/
│           │   └── micode-orchestration-base/
│           └── analysis/          # tracked notes for this version
│               ├── MAP.md
│               └── DEPS.md
├── own/
│   ├── blocks/
│   │   ├── .gitkeep
│   │   └── agent-recon-base/      # git repo (gitignored), remote: origin
│   └── plugins/
│       ├── .gitkeep
│       ├── graver/                # git repos (gitignored)
│       ├── scion/
│       ├── artificer/
│       └── loafer/
└── archive/                       # gitignored local holding pen
    └── extracted/                 # old extracted repos; deletable only on user's word
```

Tracked vs ignored:

| Path | In collection git |
|---|---|
| vendor.csv, packages.csv, .gitignore, AGENTS.md, README.md | tracked |
| .opencode/global-plugins (symlink) | tracked |
| vendor/&lt;p&gt;/&lt;v&gt;/blocks/** | tracked |
| vendor/&lt;p&gt;/&lt;v&gt;/analysis/** | tracked |
| vendor/&lt;p&gt;/&lt;v&gt;/source/ | ignored |
| own/blocks/*/, own/plugins/*/ | ignored (own repos) |
| archive/ | ignored |

# Components

## vendor.csv (replaces upstreams.csv)

```
name;version;url;ref
micode;v0.10.0;https://github.com/zyrakq/micode.git;ca3e18182818a7030288f4c3ebd21dc3bac8b7f1
```

One row per vendored version. `ref` pins the exact upstream commit the version
folder holds. The newest row per plugin is the current sync point (replaces
`SYNCED`).

## packages.csv

```
path;url;derived-from
own/blocks/agent-recon-base;git@github.com:zyrakq/agent-recon-base.git;vendor/micode/v0.10.0/blocks/micode-recon-base@v0.2.0+micode.ca3e181
own/plugins/graver;git@github.com:zyrakq/graver.git;
own/plugins/scion;git@github.com:zyrakq/scion.git;
own/plugins/artificer;git@github.com:zyrakq/artificer.git;
own/plugins/loafer;git@github.com:zyrakq/loafer.git;
```

Our repos only (vendor blocks are plain dirs, registered implicitly by the
version tree + MAP.md). The `layer` column is dropped: the `own/blocks/` vs
`own/plugins/` prefix carries the kind. `derived-from` keeps the historical
fork notation.

## Version folder anatomy: vendor/&lt;plugin&gt;/&lt;version&gt;/

- `source/` — read-only clone at the version's ref. Never edited, never
  loaded as a plugin, gitignored.
- `blocks/` — extraction snapshot, one subfolder per extracted package
  (`micode-<component>-base`), containing the package files as they stood
  (PROVENANCE.md, templates/, bin/, src/, lockfiles — everything except
  `.git`). Frozen: already-extracted content never changes; a version's
  blocks may only grow when a previously pending part is extracted from the
  same source. Content improvements never land here — they belong in
  `own/blocks/`.
- `analysis/` — `MAP.md` (traceability: upstream part → package, statuses
  `taken`/`adapted`/`skipped`/`pending`), `DEPS.md`, and per-sync
  `diff-<from>..<to>.md` reports (a report lives in the version that
  produced it).

## own/blocks/&lt;pkg&gt;

Our block packages (currently `agent-recon-base`). Independent git repos,
edited in place, `@override`/`@extension` markers, `DIFF.md` generated by
`node bin/diff-summary.js`. Plain `v<semver>` tags. The only material plugins
may build on. A new own package starts as a copy of the vendor blocks package
it builds on (initial commit), with PROVENANCE.md recording the origin; from
then on it is edited in place.

## own/plugins/&lt;name&gt;

Parked plugin repos (graver, scion, artificer, loafer). Independent git
repos. Parked = developed here, not loaded.

## .opencode/global-plugins

Symlink to `/home/archuser/.config/opencode/plugins` (same as home-repo).
Activation flow:

- Activate: `mv own/plugins/<name> .opencode/global-plugins/<name>` + add a
  row to home-repo `plugins.csv`.
- Park: move back + remove the row.

The home-repo `plugins.csv` (at home-repo root) is NOT changed by this
reorganization: the loaded micode row stays, parked plugins are not listed
there.

## AGENTS.md / README.md

Rewritten for the new model — target contents in the Appendix below. The
stale `common/`+`agents/` layout prescription is replaced by the actual
package layouts (`templates/` for prompt packages, `src/` for verbatim tool
code).

# Data Flow

## Migration (old → new)

| Current | Becomes |
|---|---|
| `upstreams.csv` | `vendor.csv` (new format above) |
| `upstream/micode` | `vendor/micode/v0.10.0/source` (mv) |
| `extracted/micode-recon-base` (repo) | content → `vendor/micode/v0.10.0/blocks/micode-recon-base/` (copy, no `.git`); repo → `archive/extracted/micode-recon-base` (mv) |
| `extracted/micode-orchestration-base` (repo) | content → `vendor/micode/v0.10.0/blocks/micode-orchestration-base/` (copy, no `.git`); repo → `archive/extracted/micode-orchestration-base` (mv) |
| `analysis/micode/MAP.md` | `vendor/micode/v0.10.0/analysis/MAP.md` (git mv + header line update) |
| `analysis/micode/DEPS.md` | `vendor/micode/v0.10.0/analysis/DEPS.md` (git mv; update path refs if any) |
| `analysis/micode/SYNCED` | dropped (git rm); ref lives in vendor.csv |
| `own/agent-recon-base` | `own/blocks/agent-recon-base` (mv) |
| `plugins/{graver,scion,artificer,loafer}` | `own/plugins/{...}` (mv) |
| `packages.csv` | new format above |
| `.gitignore` | new content below |
| — | `.opencode/global-plugins` symlink (new) |
| `AGENTS.md`, `README.md` | rewritten (Appendix) |

Ordered procedure:

1. Create `vendor/micode/v0.10.0/{blocks,analysis}`.
2. `git mv analysis/micode/MAP.md analysis/micode/DEPS.md` →
   `vendor/micode/v0.10.0/analysis/`; update MAP.md source line to point at
   `vendor/micode/v0.10.0/source/` and `vendor.csv`;
   `git rm analysis/micode/SYNCED`.
3. `mv upstream/micode vendor/micode/v0.10.0/source`;
   `git rm upstream/.gitkeep` (dir disappears).
4. `mkdir -p archive/extracted`; `mv extracted/micode-recon-base
   extracted/micode-orchestration-base archive/extracted/`;
   `git rm extracted/.gitkeep`.
5. Copy snapshot content (everything except `.git`, no node_modules) from
   `archive/extracted/<pkg>` → `vendor/micode/v0.10.0/blocks/<pkg>/`;
   `git add`.
6. `mkdir -p own/blocks own/plugins`; `mv own/agent-recon-base own/blocks/`;
   `mv plugins/graver plugins/scion plugins/artificer plugins/loafer
   own/plugins/`; `git rm own/.gitkeep plugins/.gitkeep`; create
   `own/blocks/.gitkeep`, `own/plugins/.gitkeep` (tracked).
7. `git mv upstreams.csv vendor.csv` + new content; rewrite `packages.csv`;
   rewrite `.gitignore`:
   ```
   # vendor sources: clones of specific upstream versions (vendor.csv), never committed here
   vendor/*/v*/source/
   # our repos (packages.csv), never committed here
   own/blocks/*/
   !own/blocks/.gitkeep
   own/plugins/*/
   !own/plugins/.gitkeep
   # holding pen for superseded local repos; deletable only with the user's explicit permission
   archive/
   ```
8. `mkdir -p .opencode && ln -s /home/archuser/.config/opencode/plugins
   .opencode/global-plugins`; `git add .opencode/global-plugins`.
9. Rewrite `AGENTS.md` and `README.md` (Appendix).
10. Consistency fixes inside our repos (one commit each):
    - `own/blocks/agent-recon-base`: PROVENANCE.md — replace
      `extracted/micode-recon-base` references with the vendor path; drop the
      sentence about the `micode-recon-base` remote; remove the stale git
      remote (`git remote remove micode-recon-base`); everything else stays
      (DIFF.md is generated and still valid).
    - `own/plugins/loafer`: grep for `agent-recon-base` /
      `own/agent-recon-base` / relative paths to the old location
      (recon-base.json, src/index.ts, tests, README, package.json) and
      repoint to `own/blocks/agent-recon-base`. graver/scion/artificer: grep
      too (expected: no hits).
11. Commit the collection repo.

## Sync process (new upstream version) — replaces the old one

1. Add a row to `vendor.csv` (`name;version;url;ref`) and fetch/clone into
   `vendor/<name>/<version>/source/`.
2. Diff the previous version's `source/` and `blocks/` against the new one.
3. An analyst writes
   `vendor/<name>/<version>/analysis/diff-<from>..<to>.md`: per affected
   package, what changed and a recommendation.
4. The user decides per change. Accepted changes are ported as commits into
   `own/blocks/agent-<x>-base` (markers updated, `DIFF.md` regenerated).
   Places where upstream changes touch our `@override`/`@extension` markers
   need extra attention. Rejections are recorded as `skipped` + reason in the
   report.
5. Extract accepted parts into the new version's `blocks/`; carry `MAP.md`
   and `DEPS.md` forward and update them.
6. Commit. One OpenSpec change per sync.

## Plugin lifecycle

parked (`own/plugins/<name>`, registered in packages.csv) ⇄ active
(`.opencode/global-plugins/<name>` = `~/.config/opencode/plugins/<name>`,
registered in home-repo plugins.csv). Moves only; the home-repo plugins.csv
row toggles with the move.

# Error Handling

- **Stale references after moves** — mitigated by the grep checklist (step
  10) and post-move test runs; any hit is repointed and committed in the
  affected repo.
- **Stale git remote** in agent-recon-base (`micode-recon-base` → old
  extracted path) — removed explicitly (step 10).
- **Nested `.git` inside tracked blocks** — the copy step excludes `.git`;
  verification asserts no `.git` under `vendor/`.
- **Broken tests after relocation** — agent-recon-base and loafer test
  suites run post-move; failures fixed by repointing paths, never by
  deleting tests.
- **Known data discrepancy** — `micode-orchestration-base/PROVENANCE.md`
  lists `src/tools/spawn-agent.ts` and `src/utils/errors.ts`, but the repo
  tree appears to contain only `PROVENANCE.md` and `src/session-model.ts`.
  The executor must verify: copy what exists, report the gap; do not
  silently edit the frozen PROVENANCE.
- **Repo deletion risk** — none: everything is `mv`/copy; the only removals
  are tracked plain files (`.gitkeep`s, `SYNCED`, old CSV content) via git.
- **Symlink** — absolute target, same as home-repo; if it dangles (fresh
  clone on another machine) nothing breaks — it is documentation + local
  convenience.

# Testing Strategy

Post-migration verification (all must pass):

1. `git status` clean in the collection repo; `git ls-files` matches the
   expected tracked set (registries, docs, 2 `.gitkeep`, symlink, vendor
   blocks files, vendor analysis files) — and contains no `upstream/`,
   `extracted/`, `plugins/`, `analysis/` root paths.
2. No `.git` directory under `vendor/` (blocks are plain).
3. `ls -l .opencode/global-plugins` → symlink to
   `/home/archuser/.config/opencode/plugins`.
4. `git -C vendor/micode/v0.10.0/source rev-parse HEAD` = `ca3e181…`;
   remote intact; still detached at that ref.
5. `git -C own/blocks/agent-recon-base status` clean (after its consistency
   commit); remotes: origin only; tags intact (`v0.1.0`,
   `v0.1.0+micode.ca3e181`, `v0.2.0`, `v0.2.1`).
6. Each `own/plugins/*` repo: status clean, remote origin intact.
7. Test suites: `own/blocks/agent-recon-base` (8 test files) and
   `own/plugins/loafer` (`test/*.test.mjs`) pass.
8. Collection-wide grep for stale paths (`upstream/micode`, `extracted/`,
   `own/agent-recon-base`, `upstreams.csv`, `SYNCED`) over tracked files +
   our repos → zero hits (archive/ and vendor sources excluded).

# Open Questions

- `archive/extracted/` repos are redundant after migration; deletion awaits
  the user's explicit permission (home-repo rule). Recommend deleting once
  the user confirms.
- The loaded micode plugin's package.json says `0.11.0-v2`; per the user's
  instruction the vendored version is designated `v0.10.0`. Renaming the
  version dir + vendor.csv row later is trivial.
- `.opencode/global-plugins` symlink is tracked in the collection repo
  (absolute machine-specific target). If the user prefers it untracked, it
  is a one-line change.

# Appendix: target AGENTS.md

```markdown
# agent-stack-collection

Workspace for vendoring foreign OpenCode plugins per version, keeping a
frozen extraction snapshot per version, and building our own block packages
and plugins on top. Read this file fully before any work here. These rules
are binding for every session and agent.

## Goal

- Keep every vendored version of a foreign plugin (first: micode) as one
  self-contained folder: the source clone, the blocks we managed to extract
  from it, and the analysis notes for that version.
- Keep what came from the original plugin visibly separate from what we
  added.
- Share blocks between our plugins; keep agent-specific instructions apart
  from common ones.

## Two sides

1. **Vendor (`vendor/<plugin>/<version>/`)**: frozen reference material. We
   never borrow from it; it exists to be diffed against.
   - `source/` — clone of the foreign plugin at the version's ref (see
     `vendor.csv`). READ-ONLY, gitignored. Never edited, never loaded.
   - `blocks/` — snapshot of the parts we managed to extract from that
     version. Tracked in the collection git. Already-extracted content never
     changes; a version's `blocks/` may only grow (a pending part extracted
     later from the same source). Improvements never land here — they belong
     in `own/`.
   - `analysis/` — notes for that version: `MAP.md`, `DEPS.md`, and
     `diff-<from>..<to>.md` sync reports (a report lives in the version that
     produced it).
2. **Own (`own/`)**: everything we maintain and borrow from.
   - `own/blocks/<pkg>/` — our block packages (e.g. `agent-recon-base`), one
     git repo each, gitignored here. The only material plugins may build on.
   - `own/plugins/<name>/` — our plugin repos, parked here while not loaded
     as OpenCode plugins. One git repo each, gitignored here.

Loaded plugins live in `.opencode/global-plugins/` (symlink to
`~/.config/opencode/plugins`) and depend only on `own/blocks/*`, never on
`vendor/*`. Parked plugins are registered in `packages.csv`; the home-repo
`plugins.csv` lists only plugins OpenCode actually loads.

Re-enable a parked plugin: move the repo to `.opencode/global-plugins/<name>`
and add its row to the home-repo `plugins.csv`. Park it again by moving it
back to `own/plugins/<name>` and removing the row.

## Layout

```
vendor.csv                 name;version;url;ref — vendored foreign versions
packages.csv               path;url;derived-from — our repos
vendor/<plugin>/<version>/
  source/                  clone at ref, READ-ONLY, gitignored
  blocks/                  extraction snapshot, tracked
  analysis/                MAP.md, DEPS.md, diff reports, tracked
own/
  blocks/<pkg>/            our block packages, git repo each, gitignored
  plugins/<name>/          our parked plugin repos, git repo each, gitignored
archive/                   local holding pen for superseded repos, gitignored
.opencode/
  global-plugins           symlink → ~/.config/opencode/plugins
```

## Hard rules

- A foreign plugin is NEVER loaded as an OpenCode plugin from here. It lives
  in `vendor/<plugin>/<version>/source/` only, so its hooks never fire.
  Never edit files there.
- Nothing in this collection is loaded as an OpenCode plugin: `vendor/` and
  `own/` are outside the plugin load path. `.opencode/global-plugins` is a
  symlink to the real global plugin dir and is used only as the activation
  point.
- Never modify already-extracted content in `vendor/*/*/blocks/`, and never
  put our own ideas there. Our changes go to `own/blocks/*` only.
- Every package carries `PROVENANCE.md`: source plugin, source ref, list of
  source files, and (for own packages) the vendor blocks package and tag it
  originated from.
- Prompt packages keep their templates in `templates/` (nunjucks, one file
  per agent); verbatim tool code keeps the upstream layout under `src/`.
  Agent-specific text never goes into shared templates.
- Vendor block templates are the original prompts split into the blocks
  `frontmatter`, `environment`, `purpose`, `rules`, `body` — nothing else is
  changed. Own packages edit the SAME template files in place (no
  `{% extends %}` of vendor blocks, no copy tree).
- Every own-package deviation is marked in the template at its block as
  `{# @override <block>: micode: ... || ours: ... || why: ... || risk: ... #}`
  or `{# @extension <block>: ... #}`. An unmarked change is a defect.
  `DIFF.md` in each own package is generated from these markers
  (`node bin/diff-summary.js`), never hand-written.
- Plugins use `{% extends %}` on own-block templates and override blocks;
  they never edit own-block files.
- Own packages use plain `v<semver>` git tags. Vendor versions are directory
  names; the exact upstream ref per version is pinned in `vendor.csv`.
- What we changed in an own package = diff against its fork point, recorded
  in its PROVENANCE.md.
- Never delete a git repository here without the user's explicit permission.

## Component status in MAP.md

Every upstream part has one status: `taken` (in a blocks package),
`adapted` (taken with organization-only changes), `skipped` (with reason),
`pending` (not decided yet). Rejected upstream changes are recorded as
`skipped` with a reason in the diff report so they are not rediscussed.
MAP.md lives per version: `vendor/<plugin>/<version>/analysis/MAP.md`.

## Sync process (new upstream version)

1. Add a row to `vendor.csv` (`name;version;url;ref`) and fetch/clone into
   `vendor/<name>/<version>/source/`.
2. Diff the previous version's `source/` and `blocks/` against the new one.
3. An analyst agent writes
   `vendor/<name>/<version>/analysis/diff-<from>..<to>.md`: per affected
   package, what changed and a recommendation.
4. The user decides per change. Accepted changes are ported as commits into
   `own/blocks/agent-<x>-base` (markers updated, `DIFF.md` regenerated).
   Places where upstream changes touch our `@override`/`@extension` markers
   need extra attention.
5. Extract accepted parts into the new version's `blocks/`; carry `MAP.md`
   and `DEPS.md` forward and update them.
6. Commit. Use an OpenSpec change per sync.

## Conventions

- File contents in English. Chat in the user's language.
- Terminology: plugin, skill, agent, command, rule, MCP server. No umbrella
  terms for bundles; the bundle is a plugin.
- Registration of repos here: rows in `packages.csv`; vendored versions in
  `vendor.csv`.
```

# Appendix: target README.md

```markdown
# agent-stack-collection

Vendored foreign OpenCode plugins per version (`vendor/<plugin>/<version>/`:
`source` clone + `blocks` extraction snapshot + `analysis` notes), our own
block packages and parked plugins (`own/`), and the plugin activation
symlink (`.opencode/global-plugins`). See `AGENTS.md` for the rules.
```

# Current state (as-is, for executor orientation)

- Collection repo: clean, `master` ahead 11 of `origin/master`; tracked files
  are exactly: `.gitignore`, `AGENTS.md`, `README.md`,
  `analysis/micode/{DEPS.md,MAP.md,SYNCED}`, `extracted/.gitkeep`,
  `own/.gitkeep`, `packages.csv`, `plugins/.gitkeep`, `upstream/.gitkeep`,
  `upstreams.csv`.
- `upstream/micode`: clone of `https://github.com/zyrakq/micode.git`,
  detached HEAD at `ca3e18182818a7030288f4c3ebd21dc3bac8b7f1`, no tags.
- `extracted/micode-recon-base`: git repo, 2 commits, tags
  `v0.1.0+micode.ca3e181`, `v0.2.0+micode.ca3e181`; tree: `.gitignore`,
  `PROVENANCE.md`, `bin/recon-base.js`, `bun.lock`, `package.json`,
  `package-lock.json`, `templates/{analyzer,locator,pattern-finder}.md.njk`.
- `extracted/micode-orchestration-base`: git repo, 1 commit, tag
  `v0.1.0+micode.ca3e181`; tree: `PROVENANCE.md`, `src/session-model.ts`
  (PROVENANCE additionally claims `src/tools/spawn-agent.ts`,
  `src/utils/errors.ts` — verify).
- `own/agent-recon-base`: git repo, remotes `origin`
  (`git@github.com:zyrakq/agent-recon-base.git`) and `micode-recon-base`
  (stale after migration); tags `v0.1.0`, `v0.1.0+micode.ca3e181`, `v0.2.0`,
  `v0.2.1`; 15 commits; tree includes `bin/`, `DIFF.md`, `templates/`,
  `test/` (8 files), `openspec/`, `package.json`, `PROVENANCE.md`, `README.md`.
- `plugins/{graver,scion,artificer,loafer}`: git repos, remote `origin`
  (`git@github.com:zyrakq/<name>.git`), branch `master`, clean, no tags.
- `analysis/micode/MAP.md`: header line references `upstream/micode`,
  `upstreams.csv`, `SYNCED` — must be updated during migration.
- The loaded micode plugin (`~/.config/opencode/plugins/micode`) has NO
  references to this collection — unaffected.
- Only loafer depends on `agent-recon-base` (recon agents built from its
  templates); graver/scion/artificer are expected reference-free (verify by
  grep).
