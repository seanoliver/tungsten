# Tungsten — Obsidian Theme Design

**Date:** 2026-05-21
**Status:** Approved — implementation in progress
**Author:** Sean Oliver (with Cortex)

> **Revision 2026-05-21:** Pivoted from fully-monospace to **duospaced prose (iA Writer
> Quattro) + monospace code**, and to **near-uniform heading sizes** distinguished by
> color/weight (and the `#` marker count in Live Preview). **Live Preview is the primary
> surface** — nothing is reading-view-specific. Dev live-reload uses a real-file CSS
> snippet, not the Hot Reload plugin (which reloads plugins, not themes).

## Overview

A personal Obsidian theme, built so it could be polished into a community-store
publishable theme later. The aesthetic is **minimal + warm + monospace-flavored** —
a typewriter/terminal feel rendered in warm incandescent amber tones rather than
cold greys. Body text uses a *duospaced* font (iA Writer Quattro) while code stays
true monospace (see Typography). Optimized first for the surfaces Sean actually uses
most: **code/technical notes** and **tasks/daily notes**.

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
with a **monospace-flavored, typewriter/terminal look**. No pure black, no pure
white, no cold greys. Depth comes from warmth and subtle surface shifts, not harsh
borders. **Live Preview is the primary surface**; reading view mirrors it, never the
reverse.

Type is *duospaced* for prose and *true monospace* for code (see Typography), so the
terminal character lives in code, accents, dividers, and keycaps rather than rigid
body text. **Visual hierarchy leans on color, weight, and terminal-flavored detail**
more than dramatic size changes:
- **Color** — warm accent + graded muting on headings/links.
- **Weight** — bold vs. regular across heading levels.
- **Terminal-flavored detail** — letter-spacing, divider lines, and the `#`
  heading-marker count visible in Live Preview.

## Color system

Dark-first, warm-tinted throughout. Defined once in `_tokens.scss` as the single
source of truth; dark mode (now) and light mode (later) both derive from it.

Indicative values (to be tuned during implementation):

| Role | Value (approx) | Notes |
|------|----------------|-------|
| Background base | `#1a1714` | warm near-black |
| Surface (sidebar/cards) | `#221e1a`, `#2a251f` | 2–3 warm elevations |
| Border / divider | `#423a30` | warm, clearly visible on base (`--background-modifier-border`) |
| Text primary | `#e8e0d4` | warm parchment |
| Text muted | `#b3a995` | |
| Text faint | `#7d7565` | |
| Accent primary | `#d99a4e` | signature warm amber/ochre |
| Accent secondary | clay-red | warm-dominant, not rainbow |

**Code syntax palette:** low-saturation, warm ("warm solarized" energy) — clay
keywords, olive/sage strings, gold functions, mauve constants, muted-warm comments.
Code is intended to be the *first* surface that looks great.

## Typography (duospaced prose + monospace code)

Two font *roles*: prose/UI is **duospaced**, code is **true monospace**. Duospaced
(iA Writer's term) is mostly monospace but lets wide glyphs breathe — it reads like
prose while keeping the technical/typewriter character, and it resolved the original
"fully-mono feels too rigid and a bit large" problem.

- **Prose / typing / UI** (`--font-text`, `--font-interface`) — duospaced:
  ```
  "iA Writer Quattro S", "iA Writer Quattro V", ui-monospace, monospace
  ```
- **Code blocks** (`--font-monospace`) — true monospace, unambiguous glyphs:
  ```
  "Berkeley Mono", "MonoLisa", "JetBrains Mono", ui-monospace, monospace
  ```

iA Writer Quattro is derived from IBM Plex (SIL OFL), but iA's README explicitly
discourages using their fonts in free themes for other apps — so Tungsten **does not
bundle it**. The README instead asks users to install iA Writer Quattro themselves
(free) for the intended look; the stack falls back to system monospace otherwise.
Berkeley Mono is Sean's local code font; the published default falls back to JetBrains
Mono (free). Style Settings font pickers for end-users remain a later follow-up.

**Headings** are near-uniform in size (a touch larger than body, not dramatic),
differentiated by **color grade + weight** and **always-on muted `#` markers** that
hang in the left margin, right-justified against the text and growing leftward per
level (H1 `#` … H6 `######`). The markers are synthesized with a single `::before`
per heading in **both** render paths — reading view has no `#` in the DOM, and Live
Preview hides the real `#` chars off the active line — so they stay visible regardless
of cursor. The real inline `#` chars are hidden in Live Preview to avoid duplication,
and the hover fold arrow is nudged to center in the marker-to-text gap. Sizes/weights
are driven by Obsidian's `--hN-size/weight/color`; marker color by `--heading-formatting`.
There is no longer an under-heading divider.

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
  package.json           # build / watch / dev scripts
  README.md
  docs/                  # plans / investigations / bugs
```

`theme.css` is committed (it's what Obsidian actually loads), and is the compiled
output of `src/`.

## Build & dev workflow

- **Build:** `npm run build` (`sass src/theme.scss theme.css`); `npm run watch` watches
  it. `theme.css` is the committed, shippable artifact.
- **Test vault:** a disposable Obsidian vault **inside the repo** (gitignored). The theme
  files (`manifest.json`, `theme.css`) are symlinked *individually* into
  `<vault>/.obsidian/themes/Tungsten` — symlinking the whole repo would create a
  recursive link, since the vault lives inside the repo. Keeps Sean's real vault untouched.
- **Live reload:** `npm run dev` compiles straight to a **real CSS snippet** at
  `<vault>/.obsidian/snippets/tungsten-dev.css`, enabled under Settings → Appearance →
  CSS snippets. Obsidian live-reloads snippet *files* on change — but **not through a
  symlink** (its metadata never changes, so no event fires), hence a real file written
  directly by the watcher. The Hot Reload *plugin* does **not** apply — it reloads
  plugins, not themes.
- **QA:** Sean enables the snippet once and confirms visually (Cortex can't drive the
  Obsidian UI). `theme.css` is rebuilt via `npm run build` before any commit, so the
  shipped artifact never lags the dev snippet.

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
3. **Priority surfaces** — base typography (duospaced prose + mono code) + **code** +
   **tasks/daily**.

## Deferred (follow-ups)

- Light mode (`_light.scss`).
- Style Settings toggles (fonts, accent color, options).
- Broad component polish (graph view, properties, Dataview/Bases, etc.).
- Publishing: screenshots, manifest finalization, community-store submission PR.

## Open questions

- None blocking. Palette hexes and font tuning will be refined live in Obsidian
  during implementation.
