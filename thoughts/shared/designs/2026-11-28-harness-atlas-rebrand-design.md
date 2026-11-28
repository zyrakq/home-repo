---
date: 2026-11-28
topic: "harness-atlas rebrand: own logo, favicon, header branding"
status: validated
---

# harness-atlas Rebrand Design

## Problem Statement

The harness-atlas stack was scaffolded by copying `stacks/auth/kanidm-admin`, and the branding was never replaced. The app currently ships the Kanidm Admin fox logo as favicons and carries two unused Kanidm logo SVGs — assets from a foreign project, complete with `<title>Kanidm Admin</title>` inside the files. Meanwhile the app header shows no logo at all, only a plain text label `harness-atlas`.

**Goals:**

- Replace all Kanidm-derived logo/icon assets with original harness-atlas artwork
- Put the logo in the header in place of the text label; clicking it navigates to the home page (`/`)
- Keep the existing light/dark favicon-swapping mechanism intact

## Constraints

- No framework changes; header lives in the Lit 3 root component (`app/ui/src/app-component.ts`)
- FaviconService (`app/ui/src/features/theme/services/favicon.service.ts`) swaps favicons by theme using fixed path templates (`/favicon-${theme}.ico`, `/favicon-${theme}.svg`, `/favicons/apple-${theme}.png`) and listens for `atlas-favicons-changed` — file names and locations in `app/ui/public/` must stay exactly as they are
- PNG regeneration commands are documented in `app/ui/src/features/theme/README.md` (lines ~87–97) — reuse them
- Assets in `app/ui/public/` (static) and `app/ui/src/assets/` (imported via `@/assets`) are both embedded into the release binary via rust-embed; no Dockerfile changes needed
- Brand palette to match: orange `#ff6b35` (light theme) / `#ff7a45` (dark theme); backgrounds `#f9fafb` / `#141414`
- Historical mentions of kanidm-admin as the scaffold origin in docs (e.g. `docs/MVP-PLAN.md`) are documentation, not branding — leave them alone

## Approach

Original geometric SVG mark, concept **"graph peak"**: a constellation of nodes connected by edges converging to an apex — reads as both an atlas/map and a plugin dependency graph (the product's essence). Brand-orange gradient, clean geometry that survives 16px favicon size.

Considered and rejected: a globe/meridian motif (turns to mush at 16px) and reusing the Kanidm layout with recoloring (still someone else's artwork).

## Components

1. **New logo mark** — `app/ui/src/assets/logo-light.svg` and `logo-dark.svg` (replacing the dead Kanidm files): graph-peak motif, orange gradient `#ff6b35 → #ff7a45`, dark variant lightened per existing convention
2. **New favicons** — `app/ui/public/favicon-light.svg` / `favicon-dark.svg`: same motif on a rounded tile (light tile for light theme, dark for dark) for contrast in browser tabs; replace `favicon-light.ico` / `favicon-dark.ico` too
3. **Regenerated PNGs** — `app/ui/public/favicons/{apple,192,512,32}-{light,dark}.png` regenerated from the new SVGs using the documented commands
4. **Header update** — `app/ui/src/app-component.ts`: the `.brand` anchor's text replaced by an inline SVG of the logo mark (no extra network request, themable via `currentColor`/CSS vars); anchor keeps `href="/"` so clicking navigates home; add `aria-label="harness-atlas — home"`; adjust `.brand` styles (drop bold-text styling, add logo dimensions and alignment)
5. **String sweep** — remove every user-facing "Kanidm Admin" reference: `<title>` inside all replaced SVGs, `name`/`short_name` in `app/ui/public/manifest.webmanifest` (set to harness-atlas), `<title>` in `app/ui/index.html` if it references the old branding

## Data Flow

- Theme toggle → `theme` attribute on `<html>` → FaviconService swaps favicon hrefs between the new `-light`/`-dark` files (mechanism unchanged)
- Header renders on every navigation; the inline SVG logo is part of the static `.brand` anchor markup, no state involved
- Build: Vite copies `public/` verbatim into `dist/` and bundles imported `src/assets/`; `build.rs`/rust-embed embeds both into the release binary

## Error Handling

- FaviconService paths are unchanged, so no runtime failure modes are introduced
- If PNG/ICO generation tools are unavailable in the environment, generate SVGs first (source of truth) and produce PNGs via the documented commands; ICOs from the 32px PNGs — the fallback is any local rasterizer (rsvg-convert / ImageMagick) since these are build-time artifacts, not runtime
- Verify no remaining `kanidm` references in user-facing files with a case-insensitive grep (excluding docs)

## Testing Strategy

- `bun run build` in `app/ui` succeeds; `dist/` contains the new favicon files and manifest
- Manual: header shows the logo, no text label; clicking it lands on `/`; light/dark theme toggle swaps favicons (check `<link id="icon-svg">` href and browser tab)
- Favicon legibility check at 16px and 32px
- Grep sweep: zero case-insensitive `kanidm` matches in `app/` after the change

## Open Questions

None — concept, palette, and file layout are settled. Logo taste is subjective; if the user dislikes the motif, it is a single SVG pair to iterate on.
