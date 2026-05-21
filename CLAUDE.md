# CLAUDE.md — Tungsten Obsidian theme

A personal, warm, monospace-flavored Obsidian theme: **duospaced prose (iA Writer
Quattro) + true-monospace code**, dark-first. Design doc:
`docs/plans/2026-05-21-tungsten-obsidian-theme-design.md`.

## Core rule: every change must work in Live Preview AND reading view

**Live Preview is the primary surface** — it's where Sean works almost exclusively.
Every visual change MUST be visible and verified in Live Preview. Reading view should
mirror Live Preview, never the reverse. **A change that only shows in one mode is
incomplete** — do not consider it done.

- Do NOT ship reading-view-only selectors. `.markdown-rendered <el>` targets ONLY
  reading view. For Live Preview you must also target the CodeMirror equivalents:
  - Headings: `.HyperMD-header-1` … `.HyperMD-header-6` (line); `.cm-header-N` (inline text)
  - Inline code: `.cm-inline-code`; syntax: `.cm-keyword`, `.cm-string`, `.cm-comment`, …
  - Most block elements render differently in the two paths — handle both.
- Element-level selectors present in both render paths (e.g. `kbd`, `input[type=checkbox]`)
  are fine as a single rule.
- Prefer Obsidian's built-in CSS variables (e.g. `--hN-size/weight/color`,
  `--heading-formatting`, `--text-accent`) — they drive Live Preview and reading view
  together, which is the most reliable way to keep them in sync.
- Beware CodeMirror line metrics: in Live Preview a heading is a `.cm-line`, and CM may
  constrain or override `padding`/`margin`/height. If a box-model change shows in reading
  view but not Live Preview, that's the cause — verify in Live Preview specifically.

## Build & verify

- `npm run build` → compiles `src/theme.scss` → `theme.css` (the committed, shipped artifact).
- `npm run dev` → watches and writes a **real-file** CSS snippet to the gitignored
  `test-vault/.obsidian/snippets/tungsten-dev.css` for live reload. A symlink does NOT
  trigger Obsidian's snippet watcher; the Hot Reload *plugin* only reloads plugins, not themes.
- Cortex cannot drive the Obsidian UI — **Sean confirms rendering visually**. Always say
  exactly what to look at, in Live Preview.
- Always `npm run build` before committing so `theme.css` never lags the dev snippet.
- `qa/kitchen-sink.md` exercises every surface; use it for QA.

## Architecture

Token-based SCSS. `src/_tokens.scss` is the single source of truth (palette, borders,
fonts). `src/_dark.scss` maps tokens onto Obsidian CSS variables under `.theme-dark`.
Component partials in `src/components/` consume `var(--...)`.
