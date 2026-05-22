# Tungsten

A warm, monospace-flavored Obsidian theme — **duospaced prose with true-monospace
code**, dark-first. Cozy amber-on-dark, terminal-leaning, minimal.

> Early days (v0.0.1), dark mode only. Built primarily for personal use; will be
> polished toward the community store when it's ready.

## Fonts

Tungsten is designed around two typefaces, but **works without installing anything** —
it falls back gracefully.

- **Prose & UI — [iA Writer Quattro](https://github.com/iaolo/iA-Fonts)** (free, open
  source). This *duospaced* font is what gives Tungsten its intended look. Install it
  for the full effect; without it, the theme falls back to your system monospace.
- **Code — true monospace.** Defaults to JetBrains Mono (free) if present; the author
  uses Berkeley Mono locally.

Fonts are intentionally **not bundled** — install iA Writer Quattro yourself for the
designed appearance.

## Install (manual)

1. Place this folder at `<vault>/.obsidian/themes/Tungsten/` (it must contain
   `manifest.json` and `theme.css`).
2. Settings → Appearance → Themes → select **Tungsten**.

## Develop

- `npm install`
- `npm run build` — compile `src/theme.scss` → `theme.css` (the shipped artifact)
- `npm run dev` — watch + live-reload through the test vault's CSS snippet

See `CLAUDE.md` for the dev/verify workflow and `docs/plans/` for the design doc.
