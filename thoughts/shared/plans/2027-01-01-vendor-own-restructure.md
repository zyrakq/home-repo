# Vendor/Own Restructure of agent-stack-collection — Implementation Plan

**Goal:** Reorganize `collection/agent-stack-collection` from the two-layer model
(`upstream/` + `extracted/` + `own/` + `plugins/` + root `analysis/`) into the
vendor/own model (`vendor/micode/v0.10.0/{source,blocks,analysis}`,
`own/blocks/`, `own/plugins/`, `archive/extracted/`, `.opencode/global-plugins`),
with rewritten registries and docs, consistency fixes inside our repos, and a
full verification pass.

**Architecture:** This is a file-reorganization migration, not a code feature.
Every move is `mv` (never clone-then-delete); vendor blocks are plain tracked
content (copies without `.git`); own repos stay independent git repos at new
paths; registries and docs are rewritten to the design's target texts; each
affected own repo gets its own consistency commit; the collection repo gets one
final commit; then the 8-point verification checklist runs.

**Design:** `thoughts/shared/designs/2027-01-01-vendor-own-restructure-design.md`
(single source of truth — target tree, registry/doc texts, migration table,
sync process, error handling, verification checklist, current-state appendix).

---

## Binding safety rules (apply to EVERY task)

- **NEVER delete a git repository.** No `rm -rf` of any repo, anywhere, ever.
  Old `extracted/*` repos move to `archive/extracted/` via `mv`. Deleting the
  archive is NOT part of this plan (awaits the user's explicit permission).
- **Never edit anything under `vendor/*/v*/source/`** (the upstream clone).
  Read-only. Also never `git add` it (it is gitignored).
- Never `git add -A` or `git add .` in the collection repo — always add
  explicit paths, so the gitignored `source/` clone can never be staged.
- All file contents in English. Chat replies in the user's language (Russian).
- Prefix shell commands with `rtk`. For any `git log`, `git tag`,
  `git ls-files`, or other paging command, set `GIT_PAGER=cat`.
- Do NOT push any repo to its remote (several are ahead of origin).
- The home-repo `plugins.csv` (`/home/archuser/projects/home-repo/plugins.csv`)
  is NOT changed by this reorganization.
- The loaded micode plugin (`~/.config/opencode/plugins/micode`) is untouched.
- Known data discrepancy (handle, do not fix): `extracted/micode-orchestration-base/PROVENANCE.md`
  lists `src/tools/spawn-agent.ts` and `src/utils/errors.ts`, but the repo tree
  contains only `PROVENANCE.md` and `src/session-model.ts`. Copy what exists,
  report the gap, do NOT edit the frozen PROVENANCE.

## Pre-flight (run once before Task 1.1)

```sh
cd /home/archuser/projects/home-repo/collection/agent-stack-collection
rtk git status                      # must be clean on master
GIT_PAGER=cat rtk git log --oneline -1
git -C upstream/micode rev-parse HEAD   # must print ca3e18182818a7030288f4c3ebd21dc3bac8b7f1
rtk ls extracted/micode-orchestration-base   # confirm actual tree for the discrepancy check
```

If the collection repo is not clean, STOP and report. If the upstream HEAD
differs from `ca3e181…`, STOP and report.

---

## Dependency Graph

```
Batch 1 (sequential): 1.1 -> 1.2 -> 1.3 -> 1.4 -> 1.5 -> 1.6 -> 1.7 -> 1.8
                      [migration moves + root file rewrites, order matters]
Batch 2 (parallel):   2.1, 2.2, 2.3  [consistency fixes inside own repos; depends on 1.5]
Batch 3 (sequential): 3.1            [collection repo commit; depends on batches 1+2]
Batch 4 (parallel):   4.1 .. 4.8     [verification checklist; depends on 3.1]
```

Batch 1 is sequential because each move depends on the previous layout state
(`git mv` of tracked files, `mv` of repos into freshly created dirs). Batch 2
tasks touch four different repos and run in parallel. Batch 4 tasks are
independent checks.

---

## Batch 1: Migration (sequential)

Working directory for all tasks:
`/home/archuser/projects/home-repo/collection/agent-stack-collection`

### Task 1.1: Vendor skeleton + move analysis notes (design steps 1–2)
**Files:** `vendor/micode/v0.10.0/analysis/MAP.md`, `.../DEPS.md` (moved + edited); `analysis/micode/SYNCED` removed
**Depends:** pre-flight

```sh
mkdir -p vendor/micode/v0.10.0/blocks vendor/micode/v0.10.0/analysis
git mv analysis/micode/MAP.md vendor/micode/v0.10.0/analysis/MAP.md
git mv analysis/micode/DEPS.md vendor/micode/v0.10.0/analysis/DEPS.md
git rm analysis/micode/SYNCED
```

Then edit the two moved files (only the header lines; the tables stay byte-identical):

`vendor/micode/v0.10.0/analysis/MAP.md` — replace line 3:
```markdown
Source: `vendor/micode/v0.10.0/source` (see `vendor.csv`). Upstream ref: `ca3e18182818a7030288f4c3ebd21dc3bac8b7f1`.
```

`vendor/micode/v0.10.0/analysis/DEPS.md` — replace line 3:
```markdown
Source: `vendor/micode/v0.10.0/source` at the ref pinned in `vendor.csv`.
```

**Verify:** `rtk git status` shows the two renames + one deletion staged; `rtk ls analysis` shows the directory gone (or empty and absent from git).
**Commit:** none yet (single collection commit at Task 3.1).

### Task 1.2: Move the upstream clone (design step 3)
**Files:** `vendor/micode/v0.10.0/source/` (moved clone, gitignored later); `upstream/.gitkeep` removed
**Depends:** 1.1

```sh
mv upstream/micode vendor/micode/v0.10.0/source
git rm upstream/.gitkeep
```

Do NOT `git add vendor/...` here — `source/` is never staged (its .gitignore
rule lands in Task 1.6; until then simply never add it explicitly).

**Verify:** `git -C vendor/micode/v0.10.0/source rev-parse HEAD` still prints `ca3e181…`; `rtk ls upstream` shows the directory gone; `rtk git status` shows only the `.gitkeep` deletion staged.

### Task 1.3: Archive the old extracted repos (design step 4)
**Files:** `archive/extracted/{micode-recon-base,micode-orchestration-base}/` (moved repos); `extracted/.gitkeep` removed
**Depends:** 1.2

```sh
mkdir -p archive/extracted
mv extracted/micode-recon-base extracted/micode-orchestration-base archive/extracted/
git rm extracted/.gitkeep
```

**Verify:** both repos intact under `archive/extracted/` (`git -C archive/extracted/micode-recon-base log --oneline -1` works, tags intact via `GIT_PAGER=cat git -C archive/extracted/micode-recon-base tag`); `rtk git status` shows only the `.gitkeep` deletion staged; `archive/` is untracked (gitignored in Task 1.6).

### Task 1.4: Copy the vendor blocks snapshot (design step 5)
**Files:** `vendor/micode/v0.10.0/blocks/{micode-recon-base,micode-orchestration-base}/` (new tracked content)
**Depends:** 1.3

Copy everything except `.git` and `node_modules` from the archived repos:

```sh
rsync -a --exclude='.git' --exclude='node_modules' \
  archive/extracted/micode-recon-base/ vendor/micode/v0.10.0/blocks/micode-recon-base/
rsync -a --exclude='.git' --exclude='node_modules' \
  archive/extracted/micode-orchestration-base/ vendor/micode/v0.10.0/blocks/micode-orchestration-base/
git add vendor/micode/v0.10.0/blocks
```

**Discrepancy check (report, do not fix):** run
`rtk find archive/extracted/micode-orchestration-base -type f -not -path '*/.git/*'`.
Expected: `PROVENANCE.md` and `src/session-model.ts` only. If `src/tools/spawn-agent.ts`
or `src/utils/errors.ts` exist, they are copied like everything else; if they do
not exist (expected), copy what exists and record in the final report that the
frozen PROVENANCE lists two files the tree never had. Do NOT edit the frozen
PROVENANCE.

**Verify:** `rtk find vendor -name '.git'` prints nothing; `rtk git status` shows the new blocks files staged; `vendor/micode/v0.10.0/source` is NOT among staged/untracked-added paths.

### Task 1.5: Move own repos into own/blocks and own/plugins (design step 6)
**Files:** `own/blocks/agent-recon-base/` (moved repo); `own/plugins/{graver,scion,artificer,loafer}/` (moved repos); `own/.gitkeep`, `plugins/.gitkeep` removed; `own/blocks/.gitkeep`, `own/plugins/.gitkeep` created (tracked)
**Depends:** 1.4

```sh
mkdir -p own/blocks own/plugins
mv own/agent-recon-base own/blocks/agent-recon-base
mv plugins/graver plugins/scion plugins/artificer plugins/loafer own/plugins/
git rm own/.gitkeep plugins/.gitkeep
touch own/blocks/.gitkeep own/plugins/.gitkeep
git add own/blocks/.gitkeep own/plugins/.gitkeep
```

Internal package names are NOT renamed (`agent-recon-base` stays; loafer's
internal `recon-base` naming stays).

**Verify:** `git -C own/blocks/agent-recon-base status` clean; `git -C own/plugins/loafer status` clean; `rtk ls plugins` shows the directory gone; `rtk git status` shows the two `.gitkeep` deletions and two additions staged.

### Task 1.6: Rewrite registries and .gitignore (design step 7)
**Files:** `vendor.csv` (renamed from `upstreams.csv` + new content), `packages.csv` (rewritten), `.gitignore` (rewritten)
**Depends:** 1.5

```sh
git mv upstreams.csv vendor.csv
```

Exact new content of `vendor.csv`:
```
name;version;url;ref
micode;v0.10.0;https://github.com/zyrakq/micode.git;ca3e18182818a7030288f4c3ebd21dc3bac8b7f1
```

Exact new content of `packages.csv`:
```
path;url;derived-from
own/blocks/agent-recon-base;git@github.com:zyrakq/agent-recon-base.git;vendor/micode/v0.10.0/blocks/micode-recon-base@v0.2.0+micode.ca3e181
own/plugins/graver;git@github.com:zyrakq/graver.git;
own/plugins/scion;git@github.com:zyrakq/scion.git;
own/plugins/artificer;git@github.com:zyrakq/artificer.git;
own/plugins/loafer;git@github.com:zyrakq/loafer.git;
```

Exact new content of `.gitignore`:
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

**Verify:** `rtk git status` shows `vendor.csv` renamed+modified, `packages.csv` and `.gitignore` modified; `git -C vendor/micode/v0.10.0/source status --short` still works (clone untouched); `git check-ignore -v vendor/micode/v0.10.0/source` matches the new rule; `git check-ignore own/blocks/agent-recon-base` matches `own/blocks/*/` while `git check-ignore own/blocks/.gitkeep` does NOT (negation works).

### Task 1.7: Create the .opencode/global-plugins symlink (design step 8)
**Files:** `.opencode/global-plugins` (new tracked symlink)
**Depends:** 1.6

```sh
mkdir -p .opencode
ln -s /home/archuser/.config/opencode/plugins .opencode/global-plugins
git add .opencode/global-plugins
```

Absolute target, same as home-repo. If it dangles on another machine, nothing
breaks — it is documentation + local convenience.

**Verify:** `readlink .opencode/global-plugins` prints `/home/archuser/.config/opencode/plugins`; `GIT_PAGER=cat git ls-files -s .opencode` shows mode `120000` (symlink tracked).

### Task 1.8: Rewrite AGENTS.md and README.md (design step 9)
**Files:** `AGENTS.md` (rewritten), `README.md` (rewritten)
**Depends:** 1.6 (describes the new layout)

Exact new content of `README.md`:
```markdown
# agent-stack-collection

Vendored foreign OpenCode plugins per version (`vendor/<plugin>/<version>/`:
`source` clone + `blocks` extraction snapshot + `analysis` notes), our own
block packages and parked plugins (`own/`), and the plugin activation
symlink (`.opencode/global-plugins`). See `AGENTS.md` for the rules.
```

Exact new content of `AGENTS.md` (verbatim from the design appendix):
````markdown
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
````

**Verify:** `rtk git status` shows both files modified; contents match the texts above byte-for-byte (diff against this plan if in doubt).

---

## Batch 2: Consistency fixes inside our repos (parallel — design step 10)

Each task works in a DIFFERENT git repo; run in parallel. Each repo gets at
most ONE commit. Never push.

### Task 2.1: own/blocks/agent-recon-base — PROVENANCE re-path + stale remote removal
**Repo:** `/home/archuser/projects/home-repo/collection/agent-stack-collection/own/blocks/agent-recon-base`
**Files:** `PROVENANCE.md` (edited); git remote `micode-recon-base` (removed)
**Depends:** 1.5

Edits to `PROVENANCE.md` (everything else in the file stays byte-identical;
`DIFF.md` is generated and still valid — do not touch it):

- Line 3, replace:
  `Layer 2 package. Git fork of `micode-recon-base` (extracted/micode-recon-base), base tag `v0.1.0+micode.ca3e181`.`
  with:
  `Layer 2 package. Git fork of the vendor blocks package `micode-recon-base` (`vendor/micode/v0.10.0/blocks/micode-recon-base`), base tag `v0.1.0+micode.ca3e181`.`
- Line 4, delete entirely:
  `Remote `micode-recon-base` points to the layer 1 repo.`

Then remove the stale remote (it points at the old extracted path):

```sh
git remote remove micode-recon-base
git add PROVENANCE.md
git commit -m "repath: point provenance at vendor blocks layout" -m "What: PROVENANCE.md now references vendor/micode/v0.10.0/blocks/micode-recon-base instead of the old extracted/ path; the stale micode-recon-base git remote is removed.
Why: the collection was reorganized into a vendor/own layout; the extracted layer-1 repo moved to archive/extracted and its content is tracked as vendor blocks."
```

**Verify:** `git remote -v` shows `origin` only; `grep -n 'extracted/' PROVENANCE.md` prints nothing; `git status` clean.

### Task 2.2: own/plugins/loafer — grep for stale collection paths, repoint if hit
**Repo:** `/home/archuser/projects/home-repo/collection/agent-stack-collection/own/plugins/loafer`
**Depends:** 1.5

```sh
grep -rn -E 'own/agent-recon-base|extracted/micode-recon-base|agent-recon-base' \
  --exclude-dir=.git --exclude-dir=node_modules .
```

Decision rule (planner's call, verified against the actual grep):
- Repoint ONLY hits that reference the old collection locations
  (`own/agent-recon-base`, `extracted/micode-recon-base`, or relative paths
  into them) → new path `../blocks/agent-recon-base` or the absolute
  collection path, whichever the file's style uses. Commit as
  `repath: point references at own/blocks/agent-recon-base`.
- Do NOT touch references to the external repo name `recon-base`
  (`git+ssh://git@github.com:zyrakq/recon-base.git#v0.1.0` in package.json,
  `recon-base.json` build context, `recon-base build` scripts, the local bin
  `/home/archuser/projects/home-repo/tools/recon-base/bin/recon-base.js` in
  test/agents.test.mjs, README/openspec prose). Those point at a different
  repo/path outside this collection and are unaffected by the move.

Planner's research finding (executor must re-verify): the grep above returns
hits ONLY of the second kind — loafer references the GitHub repo
`zyrakq/recon-base` and the `tools/recon-base` local bin, never the old
collection paths. Expected outcome: **no changes, no commit**; report the
pre-existing naming discrepancy (loafer's devDependency URL says
`recon-base.git` while the actual repo is `agent-recon-base`) as an
observation, out of scope for this reorganization.

**Verify:** the grep output is included in the final report; `git status` clean (either no changes made, or the repoint committed).

### Task 2.3: graver / scion / artificer — grep (expected: no hits)
**Repos:** `own/plugins/graver`, `own/plugins/scion`, `own/plugins/artificer`
**Depends:** 1.5

```sh
for p in graver scion artificer; do
  grep -rn -E 'own/agent-recon-base|extracted/|upstream/micode|upstreams.csv' \
    --exclude-dir=.git --exclude-dir=node_modules "own/plugins/$p" || echo "$p: no hits"
done
```

Expected: no hits in all three. If a hit appears, repoint it the same way as
Task 2.2 and commit in that repo (`repath: drop stale collection paths`).
Report the grep outcome per repo.

**Verify:** per-repo grep outcome recorded; `git status` clean in each.

---

## Batch 3: Collection repo commit (design step 11)

### Task 3.1: Commit the collection repo
**Repo:** `/home/archuser/projects/home-repo/collection/agent-stack-collection`
**Depends:** 1.8, 2.1, 2.2, 2.3

```sh
rtk git status          # review: renames, modifications, additions, deletions — nothing from source/ or archive/
git add vendor/micode/v0.10.0/analysis  # in case any analysis edit is unstaged
git commit -m "Restructure collection into vendor/own layout" -m "What: upstream clone and extraction snapshots move under vendor/micode/v0.10.0 (source gitignored, blocks tracked); analysis notes move into the version folder; own repos move to own/blocks and own/plugins; old extracted repos move to archive/extracted; upstreams.csv becomes vendor.csv; packages.csv drops the layer column; .gitignore, AGENTS.md and README.md are rewritten; .opencode/global-plugins symlink added.
Why: group every vendored plugin version as one self-contained folder with its own analysis, separate borrowable own material from frozen vendor material, and enable side-by-side upstream versions."
```

**Verify:** `rtk git status` clean; `GIT_PAGER=cat rtk git log --oneline -2` shows the new commit on top.

---

## Batch 4: Verification checklist (parallel — design "Testing Strategy")

All eight checks must pass. Run after Task 3.1. Collect every result (and any
deviation) into the final report.

### Task 4.1: Tracked-file set + clean status
```sh
rtk git status                                   # clean
GIT_PAGER=cat rtk git ls-files
```
Expected tracked set: `.gitignore`, `AGENTS.md`, `README.md`, `vendor.csv`,
`packages.csv`, `.opencode/global-plugins`, `own/blocks/.gitkeep`,
`own/plugins/.gitkeep`, `vendor/micode/v0.10.0/analysis/{MAP.md,DEPS.md}`, and
the vendor blocks files under `vendor/micode/v0.10.0/blocks/`. NO paths under
`upstream/`, `extracted/`, `plugins/`, or root `analysis/`.

### Task 4.2: No nested .git under vendor/
```sh
rtk find vendor -name '.git'        # must print nothing
rtk find vendor -name 'node_modules' # must print nothing
```

### Task 4.3: Symlink
```sh
readlink .opencode/global-plugins   # /home/archuser/.config/opencode/plugins
GIT_PAGER=cat git ls-files -s .opencode   # mode 120000
```

### Task 4.4: Source clone intact
```sh
git -C vendor/micode/v0.10.0/source rev-parse HEAD
# ca3e18182818a7030288f4c3ebd21dc3bac8b7f1
git -C vendor/micode/v0.10.0/source remote -v   # origin -> zyrakq/micode.git
git -C vendor/micode/v0.10.0/source status      # detached HEAD at that ref
```

### Task 4.5: agent-recon-base repo state
```sh
git -C own/blocks/agent-recon-base status        # clean (after Task 2.1 commit)
git -C own/blocks/agent-recon-base remote -v     # origin only
GIT_PAGER=cat git -C own/blocks/agent-recon-base tag
# v0.1.0, v0.1.0+micode.ca3e181, v0.2.0, v0.2.1
```

### Task 4.6: Plugin repos state
```sh
for p in graver scion artificer loafer; do
  git -C own/plugins/$p status --short && echo "$p: dirty" || true
  git -C own/plugins/$p remote -v
done
```
Each: clean, remote `origin` (`git@github.com:zyrakq/<name>.git`).

### Task 4.7: Test suites
```sh
cd own/blocks/agent-recon-base && npm test        # node --test test/ — 8 test files must pass
cd ../plugins/loafer && node --test test/         # test/*.test.mjs must pass
```
On failure: fix by repointing paths (commit in the affected repo), never by
deleting or skipping tests. Note: loafer's `test/agents.test.mjs` uses the
absolute bin path `/home/archuser/projects/home-repo/tools/recon-base/bin/recon-base.js`
(outside the collection) — unaffected by the move; if that path itself is
missing, report it, do not edit the test.

### Task 4.8: Collection-wide stale-path grep
```sh
grep -rn -E 'upstream/micode|extracted/|own/agent-recon-base|upstreams.csv|SYNCED' \
  --exclude-dir=.git --exclude-dir=source --exclude-dir=archive \
  --exclude-dir=node_modules \
  vendor own vendor.csv packages.csv AGENTS.md README.md .gitignore .opencode
```
Expected: zero hits. Decision rule for any hit: fix live/config references and
commit in the owning repo; if a hit is inside a historical document (e.g. an
archived `openspec/changes/archive/*` file in an own repo that describes the
past state), do NOT rewrite it — list it in the final report as a
historical-document exception.

---

## Final report (to the orchestrator, in Russian)

Must include:
1. What changed (tree summary, per design target).
2. Verification results: all 8 checklist points pass/fail with outputs.
3. The orchestration-base PROVENANCE discrepancy finding (files actually copied).
4. loafer grep outcome + the pre-existing `recon-base` vs `agent-recon-base`
   repo-name observation (out of scope, unchanged).
5. Open items: `archive/extracted/` deletion awaits the user's explicit
   permission; no repo was pushed; home-repo `plugins.csv` untouched; loaded
   micode plugin unaffected.
