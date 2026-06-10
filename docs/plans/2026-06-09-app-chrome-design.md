# Tungsten App Chrome — Design

**Scope:** the full frame around the editor — left/right sidebars, file explorer +
nav panels, tab headers, ribbon, status bar. Buttons/inputs/modals stay in `_ui.scss`
for a later pass. Light mode out of scope (as everywhere).

**Decisions (settled with Sean, 2026-06-09):**

- **Full chrome in one pass** — surfaces share selectors and visual language.
- **Compact, terminal-like density** — tighter nav rows, ~13px panel type.
- **Active state = amber text, no fill** — terminal-prompt energy, matches links.
- **Ribbon stays, restyled quietly** — faint icons, amber hover/active.
- **Variable-first + surgical selectors** — Obsidian's built-in chrome variables
  (`--nav-item-*`, `--tab-*`, `--ribbon-*`, `--divider-color`, `--status-bar-*`)
  first; custom selectors only where variables can't reach (density, hover tints).

## Principle

The chrome is a quiet warm frame around the editor. It never competes with content:
faint text, no fills, amber only for "you are here" and hover. Depth comes from the
existing surface elevations (`#1a1714` editor → `#221e1a` panels → `#2a251f` raised),
not borders.

## Surfaces

### 1. Panels & layout

Sidebars and tab containers on `--background-secondary` (`#221e1a`). Divider between
sidebar and editor: warm border token at ~50% opacity — present, not drawn-on.
Variables: `--divider-color` (+ backgrounds already wired in `_dark.scss`).

### 2. File explorer / nav

- Compact: `--nav-item-size: 13px`, reduced row padding (variable + small custom rule).
- Folders muted parchment; files slightly fainter.
- Active file: amber text, transparent background
  (`--nav-item-color-active`, `--nav-item-background-active: transparent`).
- Hover: faint `#2a251f` row tint. Chevrons + file/folder icons faint, no accent.

### 3. Tab headers

- Compact height, duospaced font ~13px.
- Inactive: faint text on panel surface.
- Active: amber text + editor-background fill so the tab reads as connected to the
  page below ("lit tab" via color, not shape).
- Variables: `--tab-text-color-focused-active-current`, `--tab-background-active`;
  fallback selectors if needed.

### 4. Ribbon

Stays. Background matches sidebar surface, icons `--text-faint`, amber on
hover/active. Variables: `--ribbon-background` + an icon-color rule.

### 5. Status bar

Faint **code-font** text (the one chrome surface using the mono stack — terminal
status line). Background matches base; top border at the same 50%-opacity treatment.

## Architecture

All chrome styling lives in `src/components/_sidebar.scss` (responsibility: "app
chrome"), consuming existing tokens. No new tokens unless tuning demands one.

## Verification

`npm run build` + Sean eyeballs the test vault. Chrome renders identically in Live
Preview and reading view, so QA is lighter than editor surfaces: check explorer
(active file, hover, folder collapse), open 3+ tabs (active vs inactive, focused vs
unfocused window), ribbon hover, status bar.
