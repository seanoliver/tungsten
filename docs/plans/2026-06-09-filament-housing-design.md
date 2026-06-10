# Tungsten "Filament & Housing" — Design

**Brief (settled with Sean, 2026-06-09):** the chrome pass shipped earlier today is
too subtle — using Tungsten should feel *really different* from a normal Obsidian
theme. Scope: **chrome only** (editor surfaces stay as shipped). Direction: **glow +
terminal hardware, layered. Static only — no animation, ever.**

## The idea

Tungsten is the incandescent filament. So: the **editor is the lit filament; the
chrome is the dark housing around it.** One structural inversion plus four
signatures.

## 1. Elevation inversion (the engine)

New token `$bg-housing: #141110` — warm near-black, *darker* than the editor base
(`#1a1714`). Today the sidebar is lighter than the editor (standard theme grammar);
inverted, the editor becomes the brightest thing on screen the moment the app opens.

- Sidebars (`--background-secondary`), tab strip, ribbon, status bar → housing.
- `--background-secondary-alt` stays `#2a251f` (kbd keycaps etc. unaffected).
- Code blocks already decoupled (`--code-background` pins surface-2) — verified
  via grep before this design was written.
- Chrome hover tint re-tunes to `$bg-base` (`#1a1714`): hovering raises a row
  *toward the light*.

## 2. Glow on actives (the identity)

Static amber halo — `text-shadow: 0 0 8px rgba($accent, ~0.45)` — on exactly two
things: the **active tab title** and the **active file** in the explorer. Ribbon
icons are SVG, so their hover glow uses `filter: drop-shadow(...)`. Nothing else
glows: glow means "this is the live thing," and only one tab and one file are ever
live.

## 3. Prompt marker

The active file gets a `❯ ` prefix in amber (`::before` on the active nav title).
With the glow, the explorer reads like a shell prompt parked at your current file.
Selectors verified against the live DOM/app bundle before use.

## 4. tmux status line

Status bar sits on housing in faint mono (already shipped), plus a solid amber
block segment at the left end containing a `❯` glyph (CSS can't read the vault
name). Unmistakably a tmux/powerline bar.

## 5. What doesn't change

Editor surfaces, nav density, tab variables, divider treatment — today's chrome
pass stays; this layers on top. No motion anywhere.

## Verification

Build + Sean's eyeball, as always. The inversion is the risky step (anything else
consuming `--background-secondary` shifts with it) and gets its own checkpoint:
spot-check settings modal, search panel, and popovers after flipping it.
