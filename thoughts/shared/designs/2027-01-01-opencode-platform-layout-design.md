---
date: 2027-01-01
topic: "Move opencode content under platforms/opencode with block categories"
status: validated
---

# Problem Statement

The collection now hosts more than one platform: `platforms/qwencode/` holds
the qwencode work. The original OpenCode-specific material (`vendor/`, `own/`,
`vendor.csv`, `packages.csv`) still sits at the collection root, breaking the
platform symmetry. In addition, blocks have no category level, while the
qwencode layout uses `<category>/<block>` ids (e.g. `recon/codebase-recon`,
`core/zhdun`).

# Constraints

- Move only (`mv` / `git mv`); never delete or clone-then-delete git repos.
- Never edit `vendor/*/v*/source/` (the upstream clone).
- Never push; commit only in the local collection repo (and, optionally, the
  `agent-recon-base` repo for its path note).
- Do not rename existing package names (`micode-recon-base`,
  `micode-orchestration-base`, `agent-recon-base` stay as-is).
- File contents stay English; Russian only inside `platforms/qwencode`.
- Do not modify already-extracted vendor block contents (`vendor/*/*/blocks/`
  content moves unchanged; only its path gains a category level).
- Keep the `.opencode/global-plugins` activation symlink at the collection
  root (OpenCode reads `.opencode` at the workspace root).

# Approach

Move all OpenCode-specific material under `platforms/opencode/`, mirroring
`platforms/qwencode/own/blocks/<category>/<block>/`. Add one category
directory level in both vendor snapshot blocks and own block packages.
Keep cross-platform collection files at the root: `.opencode/`, `AGENTS.md`,
`README.md`, `.gitignore`.

Category mapping:

| Old path | New path |
| --- | --- |
| `vendor/micode/v0.10.0/blocks/micode-recon-base` | `platforms/opencode/vendor/micode/v0.10.0/blocks/recon/micode-recon-base` |
| `vendor/micode/v0.10.0/blocks/micode-orchestration-base` | `platforms/opencode/vendor/micode/v0.10.0/blocks/orchestration/micode-orchestration-base` |
| `own/blocks/agent-recon-base` | `platforms/opencode/own/blocks/recon/agent-recon-base` |
| `own/plugins/{graver,scion,artificer,loafer}` | `platforms/opencode/own/plugins/{graver,scion,artificer,loafer}` |
| `vendor/micode/v0.10.0/source/` | `platforms/opencode/vendor/micode/v0.10.0/source/` |
| `vendor/micode/v0.10.0/analysis/` | `platforms/opencode/vendor/micode/v0.10.0/analysis/` |
| `vendor.csv`, `packages.csv` | `platforms/opencode/vendor.csv`, `platforms/opencode/packages.csv` |

Rejected alternatives:
- Duplicating root as a symlink to platform — adds indirection and breaks git
  tracking of tracked files.
- Keeping vendor.csv/packages.csv at root — they are per-platform registries;
  qwencode has its own layout and the platform dir is the natural home.

# Architecture

```
platforms/
  qwencode/                      unchanged, Russian content
  opencode/
    vendor.csv
    packages.csv
    vendor/micode/v0.10.0/
      source/                    gitignored clone, never edited
      blocks/
        recon/micode-recon-base/
        orchestration/micode-orchestration-base/
      analysis/{MAP.md,DEPS.md}
    own/
      blocks/recon/agent-recon-base/     git repo, gitignored
      plugins/{graver,scion,artificer,loafer}/  git repos, gitignored
.opencode/global-plugins -> ~/.config/opencode/plugins   (root, unchanged)
AGENTS.md, README.md, .gitignore                          (root, updated)
```

Block identity becomes `<category>/<block>`; package directory names and
package manifests stay unchanged.

# Components

- **Collection git**: `git mv` for tracked vendor block files and analysis
  notes; `mv` for untracked/gitignored `source/` and own package/plugin repos.
- **`.gitignore`**: path patterns updated to
  `platforms/opencode/vendor/*/v*/source/`,
  `platforms/opencode/own/blocks/*/*/`, `platforms/opencode/own/plugins/*/`,
  with existing `.gitkeep` exceptions re-pointed.
- **`packages.csv`**: `path` and `derived-from` updated to the new locations.
- **`AGENTS.md` / `README.md`**: every `vendor/...` and `own/...` reference
  updated to `platforms/opencode/...`; document the category level in blocks.
- **Vendor analysis notes**: fix leading path mentions in `MAP.md`/`DEPS.md`
  to the new root-relative path.
- **`agent-recon-base` repo**: update the vendor block path mentioned in its
  `PROVENANCE.md` and commit locally (no push).

# Data Flow

Not applicable (repository-layout change).

# Error Handling

- If `git mv` fails for a tracked file due to differing destination, fall
  back to plain `mv` followed by `git add -A` on the destination.
- Never remove the original directory tree wholesale; move entries
  individually and delete only emptied non-repo directories (safe — no git
  repository inside).
- After the move, verify all `own` git repos still have their `.git`
  directories and that `vendor/micode/v0.10.0/source` is present.

# Testing Strategy

- `git status` after the move shows only renames/updates, no stray root
  `vendor/` or `own/`; untracked `thoughts/` untouched.
- `git ls-files` under `platforms/opencode/vendor` lists all 18 previously
  tracked vendor files at their new paths.
- `git grep -nE '(^|[^a-z])/(vendor|own)/'` and `kind of obsolete path search`
  find no old-root references in tracked files (except intentional mentions
  of platform-relative layout in docs).
- `ls platforms/opencode/own/blocks/recon/agent-recon-base/.git` exists;
  plugin repos exist under new path; symlink `.opencode/global-plugins`
  still resolves.
- Symlink count under `platforms/qwencode` unchanged (qwencode untouched).

# Open Questions

None. Category mapping for the three existing packages is fixed above.
