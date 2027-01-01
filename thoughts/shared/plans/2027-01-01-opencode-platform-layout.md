# OpenCode Platform Layout Implementation Plan

**Goal:** Move all OpenCode-specific collection content (`vendor/`, `own/`,
`vendor.csv`, `packages.csv`) under `platforms/opencode/` and add a category
directory level to blocks, mirroring `platforms/qwencode/own/blocks/<category>/<block>/`.

**Architecture:** Pure repository-layout migration. Tracked files move with
`git mv` (preserves history); gitignored/untracked git repos and clones move
with plain `mv` (preserves `.git`). Package names unchanged; block identity
becomes `<category>/<block>` via directory structure only.

**Design:** `thoughts/shared/designs/2027-01-01-opencode-platform-layout-design.md`

**Working repo:** `/home/archuser/projects/home-repo/collection/agent-stack-collection`
(HEAD `08f297e`). All commands run from this directory unless noted.

**Safety rules (binding):**
- `mv` / `git mv` only. NEVER delete or clone-then-delete a git repo.
- NEVER edit anything under `vendor/micode/v0.10.0/source/`.
- NEVER push any repo.
- File contents in English; chat in Russian.
- Do not modify extracted vendor block *contents* (`blocks/*/…` files move
  unchanged; only `analysis/MAP.md`, `analysis/DEPS.md` get path fixes).

---

## Phase 1: Move top-level entries (sequential, one shell session)

**Depends:** none.

```sh
mkdir -p platforms/opencode
git mv vendor platforms/opencode/vendor
git mv own platforms/opencode/own
git mv vendor.csv platforms/opencode/vendor.csv
git mv packages.csv platforms/opencode/packages.csv
```

`git mv` on a directory renames it wholesale — tracked files, `.gitkeep`
files, the gitignored `source/` clone, and the nested git repos
(`own/blocks/agent-recon-base`, `own/plugins/*`) all move together with their
`.git` dirs intact. If `git mv` refuses on any entry (e.g. untracked-content
error), fall back: `mv <entry> platforms/opencode/<entry>` then
`git add -A platforms/opencode/<entry> vendor own 2>/dev/null; git add -A .`
— but try `git mv` first.

**Verify:**
```sh
git status --short | head -30        # renames only, no deletions
test -d platforms/opencode/vendor/micode/v0.10.0/source/.git && echo source-ok
test -d platforms/opencode/own/blocks/agent-recon-base/.git && echo arb-ok
for p in graver scion artificer loafer; do test -d platforms/opencode/own/plugins/$p/.git || echo "MISSING $p"; done
```

---

## Phase 2: Add category level to blocks (sequential)

**Depends:** Phase 1.

```sh
cd platforms/opencode/vendor/micode/v0.10.0/blocks
mkdir recon orchestration
git mv micode-recon-base recon/micode-recon-base
git mv micode-orchestration-base orchestration/micode-orchestration-base

cd /home/archuser/projects/home-repo/collection/agent-stack-collection
mv platforms/opencode/own/blocks/agent-recon-base platforms/opencode/own/blocks/recon/agent-recon-base
```

`agent-recon-base` is a gitignored git repo → plain `mv` (its `.git` moves
with it). The vendor block moves are `git mv` (tracked content).

**Verify:**
```sh
git ls-files platforms/opencode/vendor/micode/v0.10.0/blocks | grep -c recon/   # >0
test -d platforms/opencode/own/blocks/recon/agent-recon-base/.git && echo ok
ls platforms/opencode/vendor/micode/v0.10.0/blocks        # only recon/ orchestration/
```

---

## Phase 3: File updates (parallel-able, but small — do sequentially)

**Depends:** Phase 2.

### 3.1 `.gitignore` (root)

Replace the vendor/own section with:

```
# vendor sources: clones of specific upstream versions (vendor.csv), never committed here
platforms/opencode/vendor/*/v*/source/
# our repos (packages.csv), never committed here
platforms/opencode/own/blocks/*/*/
!platforms/opencode/own/blocks/.gitkeep
platforms/opencode/own/plugins/*/
!platforms/opencode/own/plugins/.gitkeep
# holding pen for superseded local repos; deletable only with the user's explicit permission
archive/
```

Note: `own/blocks/*/*/` matches `<category>/<pkg>`; the category dir itself
(`recon/`) is not ignored but empty dirs are untracked anyway. The single
`own/blocks/.gitkeep` moved in Phase 1 stays at `platforms/opencode/own/blocks/.gitkeep`.

### 3.2 `platforms/opencode/packages.csv`

```csv
path;url;derived-from
platforms/opencode/own/blocks/recon/agent-recon-base;git@github.com:zyrakq/agent-recon-base.git;platforms/opencode/vendor/micode/v0.10.0/blocks/recon/micode-recon-base@v0.2.0+micode.ca3e181
platforms/opencode/own/plugins/graver;git@github.com:zyrakq/graver.git;
platforms/opencode/own/plugins/scion;git@github.com:zyrakq/scion.git;
platforms/opencode/own/plugins/artificer;git@github.com:zyrakq/artificer.git;
platforms/opencode/own/plugins/loafer;git@github.com:zyrakq/loafer.git;
```

### 3.3 `platforms/opencode/vendor/micode/v0.10.0/analysis/MAP.md` and `DEPS.md`

Line 3 in each: `vendor/micode/v0.10.0/source` →
`platforms/opencode/vendor/micode/v0.10.0/source`. Nothing else changes.

### 3.4 `AGENTS.md` (root)

- Every `vendor/...`, `own/...`, `vendor.csv`, `packages.csv` path mention →
  `platforms/opencode/...` prefix. Do NOT touch `.opencode/` mentions or
  `archive/`.
- Update the Layout tree to the design's Architecture tree (add
  `platforms/qwencode/` line: "qwencode platform content (Russian)" and the
  category level: `own/blocks/<category>/<pkg>/`, vendor
  `blocks/<category>/<pkg>/`).
- Add one sentence: block identity is `<category>/<block>`; category is
  derived from the block's domain (e.g. `recon`, `orchestration`); package
  directory names are unchanged.

### 3.5 `README.md` (root)

Same path prefixing; show the new layout tree from the design.

### 3.6 `platforms/opencode/own/blocks/recon/agent-recon-base/PROVENANCE.md`

Line 3: `vendor/micode/v0.10.0/blocks/micode-recon-base` →
`platforms/opencode/vendor/micode/v0.10.0/blocks/recon/micode-recon-base`.
Commit **inside that repo** (do NOT push):

```
git -C platforms/opencode/own/blocks/recon/agent-recon-base add PROVENANCE.md
git -C platforms/opencode/own/blocks/recon/agent-recon-base commit -m "docs: update vendor block path after platform restructure"
```

(git-commit skill format: header ≤50 chars — the above is 52; use
`docs: fix vendor block path in provenance` = 41 chars.)

**Verify Phase 3:**
```sh
git diff --check
git grep -n "vendor/micode" -- ':!platforms/qwencode' | grep -v platforms/opencode || echo clean
```

---

## Phase 4: Commit collection

**Depends:** Phase 3.

```sh
git add -A
git commit
```

Commit message (git-commit skill format, English, header ≤50 chars):

```
Move opencode content under platforms/opencode

what:
- git mv vendor/, own/, vendor.csv, packages.csv to platforms/opencode/
- add category level: vendor blocks recon/ and orchestration/,
  own block agent-recon-base under recon/
- update .gitignore, packages.csv, AGENTS.md, README.md,
  vendor MAP.md/DEPS.md paths

why:
- mirror the qwencode platform layout and its <category>/<block>
  block ids now that the collection hosts multiple platforms
```

---

## Phase 5: Verification (after commit)

**Depends:** Phase 4.

```sh
# 1. All 18 previously tracked vendor files present at new paths
git ls-files platforms/opencode/vendor | wc -l          # expect 18
git ls-files platforms/opencode | grep .gitkeep          # 4 gitkeeps

# 2. No stale root dirs
test ! -e vendor && test ! -e own && test ! -e vendor.csv && test ! -e packages.csv && echo ok

# 3. Git repos intact
for d in platforms/opencode/own/blocks/recon/agent-recon-base \
         platforms/opencode/own/plugins/graver \
         platforms/opencode/own/plugins/scion \
         platforms/opencode/own/plugins/artificer \
         platforms/opencode/own/plugins/loafer; do
  test -d "$d/.git" || echo "MISSING .git: $d"
done
test -d platforms/opencode/vendor/micode/v0.10.0/source/.git && echo source-ok

# 4. Symlink still resolves
readlink -e .opencode/global-plugins >/dev/null && echo symlink-ok

# 5. No stale old-root references in tracked files (excluding qwencode docs
#    and intentional platform-relative mentions)
git grep -nE '(^|[^a-zA-Z./])vendor/' -- ':!platforms/qwencode' || echo clean
git grep -nE '(^|[^a-zA-Z./])own/'    -- ':!platforms/qwencode' || echo clean

# 6. qwencode untouched: symlink count unchanged (was 20)
find platforms/qwencode -type l | wc -l

# 7. Working tree clean except untracked thoughts/
git status --short
```

All checks must pass. If check 5 flags a hit, judge it: real stale path →
fix and amend; intentional mention of the platform-relative layout in docs →
leave.

---

## Task Summary

| # | Task | Depends | Type |
|---|------|---------|------|
| 1 | Move top-level entries into platforms/opencode | none | git mv / mv |
| 2 | Add category level to vendor + own blocks | 1 | git mv / mv |
| 3 | Update .gitignore, packages.csv, MAP/DEPS, AGENTS.md, README.md, PROVENANCE.md (+ local commit in agent-recon-base) | 2 | edits |
| 4 | Commit collection | 3 | git commit |
| 5 | Verify | 4 | checks |

This is a migration, not code: no tests, no TDD. Verification is the Phase 5
checklist. Nothing is pushed; `thoughts/` stays untracked.
