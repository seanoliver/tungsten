# Tungsten — Obsidian Theme Design

**Date:** 2026-05-21
**Status:** Approved (design phase)
**Author:** Sean Oliver (with Cortex)

## Overview

A personal Obsidian theme, built so it could be polished into a community-store
publishable theme later. The aesthetic is **minimal + warm + monospace-first** —
a typewriter/terminal feel rendered in warm incandescent amber tones rather than
cold greys. Optimized first for the surfaces Sean actually uses most: **code/technical
notes** and **tasks/daily notes**.

### Goals
- A distinctive, cohesive theme that feels like *one idea* executed well.
- Maintainable enough to grow toward publishing without a rewrite.
- Dark-first; light mode is a planned follow-up, not part of the kickoff.
- Personal use is the priority; publishability is the north star, not a current requirement.

### Non-goals (for the kickoff)
- Light mode (deferred — architecture supports it via shared tokens).
- Style Settings plugin toggles (deferred — font/color overrides come later).
- Broad component coverage and polish (deferred — kickoff covers priority surfaces).
- Community-store submission (future).

## Identity

**Name: Tungsten** — the glowing incandescent filament: warm, cozy light in the
dark, paired with the technical/elemental substance that suits a monospace
terminal aesthetic. The name lives only in `manifest.json` and the theme folder
name.

Alternates considered: Kelvin, Phosphor, Filament, Ember.

## Aesthetic direction

Minimal and typography-forward, but **warm and cozy** rather than cold/clinical —
and **monospace-first**: a typewriter/terminal look. No pure black, no pure white,
no cold greys. Depth comes from warmth and subtle surface shifts, not harsh borders.

Because everything is monospace, **visual hierarchy cannot rely on typeface
contrast.** It is built from:
- **Size** — a restrained type scale.
- **Weight** — requires a mono with multiple weights.
- **Color** — warm accent on headings/links.
- **Terminal-flavored detail** — letter-spacing + uppercase headings, rule/divider lines.

## Color system

Dark-first, warm-tinted throughout. Defined once in `_tokens.scss` as the single
source of truth; dark mode (now) and light mode (later) both derive from it.

Indicative values (to be tuned during implementation):

| Role | Value (approx) | Notes |
|------|----------------|-------|
| Background base | `#1a1714` | warm near-black |
| Surface (sidebar/cards) | `#221e1a`, `#2a251f` | 2–3 warm elevations |
| Text primary | `#e8e0d4` | warm parchment |
| Text muted | `#b3a995` | |
| Text faint | `#7d7565` | |
| Accent primary | `#d99a4e` | signature warm amber/ochre |
| Accent secondary | clay-red | warm-dominant, not rainbow |

**Code syntax palette:** low-saturation, warm ("warm solarized" energy) — clay
keywords, olive/sage strings, gold functions, mauve constants, muted-warm comments.
Code is intended to be the *first* surface that looks great.

## Typography (monospace-first, two fonts)

Everything is monospace — editor, reading view, **and** UI chrome (sidebars,
settings, ribbons). Two font *roles* restore prose/code contrast within the mono
constraint. Each role is a **font stack**: Sean's preferred (paid) font first so it
wins locally, a free font as the publish-safe fallback, generic mono last.

- **Prose / typing / UI** (`--font-text`, `--font-interface`) — warm, characterful:
  ```
  "Operator Mono", "MonoLisa", "Cascadia Code", ui-monospace, monospace
  ```
- **Code blocks** (`--font-monospace`) — crisp, terminal-clean, unambiguous glyphs:
  ```
  "Berkeley Mono", "MonoLisa", "JetBrains Mono", ui-monospace, monospace
  ```

Locally Sean gets Berkeley Mono (code) + Operator Mono (prose). The published theme
falls back to JetBrains Mono + Cascadia Code — both free. No font files are bundled
(licensing). Style Settings font pickers for end-users are a later follow-up.

Other type decisions: generous line-height, sane line length (measure), restrained
heading scale. The known tradeoff — mono is marginally slower/wider for long-form
prose — is acceptable because prose is not the primary use, and mono-first is a
recognized, marketable niche.

## Architecture / file layout

```
obsidian-theme/
  manifest.json          # required by Obsidian (name, version, author, minAppVersion)
  theme.css              # COMPILED output — what Obsidian loads (committed)
  src/
    theme.scss           # entry point, imports partials
    _tokens.scss         # palette, spacing, radius, type scale — source of truth
    _dark.scss           # .theme-dark variable assignments
    _light.scss          # .theme-light — stub now, fill later
    _base.scss           # typography + layout primitives
    components/
      _code.scss         # code blocks + syntax        (priority)
      _checklists.scss   # tasks                        (priority)
      _callouts.scss
      _tables.scss
      _headings.scss
      _editor.scss
      _sidebar.scss
      _ui.scss           # buttons, inputs, modals, etc.
  package.json           # sass + watch scripts
  README.md
  docs/                  # plans / investigations / bugs
```

`theme.css` is committed (it's what Obsidian actually loads), and is the compiled
output of `src/`.

## Build & dev workflow

- **Build:** `sass src/theme.scss theme.css`; plus a `watch` script (`sass --watch`).
- **Test vault:** a disposable Obsidian vault **inside the repo** (gitignored), with
  the repo symlinked into `<vault>/.obsidian/themes/Tungsten`. Keeps Sean's real vault
  untouched.
- **Loop:** `sass --watch` → save → theme reloads near-instantly (Obsidian reload or
  the Hot Reload community plugin). Sean enables the theme once in
  Settings → Appearance; visual QA is confirmed by Sean (Cortex can't drive the
  Obsidian UI).

## QA harness

No unit tests for CSS. A **"kitchen-sink" markdown note** in the test vault exercises
every component (code-heavy block, task list, daily-note layout, tables, callouts,
long prose, full heading scale). Eyeball it after each change to catch regressions.

## Robustness

- Font stacks fall back gracefully (paid → free → generic).
- Color tokens have sensible defaults; theme must never break core Obsidian
  functionality or layout.
- Mind contrast/accessibility when tuning the warm palette.

## Kickoff scope (what we build first)

1. **Scaffold** — `manifest.json`, `package.json`, `src/` structure, build/watch
   scripts, gitignored test vault + kitchen-sink note.
2. **Tokens + dark mode** — `_tokens.scss` (warm palette) wired through `_dark.scss`.
3. **Priority surfaces** — base typography (two-font mono-first) + **code** +
   **tasks/daily**.

## Deferred (follow-ups)

- Light mode (`_light.scss`).
- Style Settings toggles (fonts, accent color, options).
- Broad component polish (graph view, properties, Dataview/Bases, etc.).
- Publishing: screenshots, manifest finalization, community-store submission PR.

## Open questions

- None blocking. Palette hexes and font tuning will be refined live in Obsidian
  during implementation.
