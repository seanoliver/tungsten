# Tungsten Editor Focus Chain — Design

**Brief (settled with Sean, 2026-06-09):** the filament & housing chrome feels
disconnected from the quieter editor. Fix: **extend the focus chain inward** — the
chrome's language (glow = the live thing, amber = where you are) continues into the
editor, ending at the caret. Chrome → editor becomes one gradient of attention.

**Discipline rule:** glow is reserved for the live note's *name* (tab title, file in
explorer, inline title). Everything deeper in the chain is amber **tint**, not glow —
the effect funnels, it doesn't bloom.

## The chain

| Link | Treatment | Mechanism (verified in app bundle 2026-06-09) |
|------|-----------|-----------------------------------------------|
| Active tab | amber + glow | shipped (filament & housing) |
| Active file | amber + glow + `❯` | shipped (filament & housing) |
| **Inline title** | amber + same 8px glow | `--inline-title-color` + `.inline-title` text-shadow |
| **Caret** | amber | `--caret-color` (Obsidian consumes it directly) |
| **Active line** | warm tint, ~4% alpha amber | `.cm-line.cm-active` / `.cm-activeLine` background |
| **Selection** | amber ~20% alpha | `--text-selection` |

## Notes

- Active-line classes: CM6 uses `.cm-activeLine`; Obsidian Live Preview lines also
  carry `.cm-active`. Target both.
- Selection replaces stock blue-gray — the one remaining cold color in the editor.
- 4% active-line alpha sits far below the 18% `==highlight==` tint; flagged as the
  most likely candidate to annoy during long writing — trivially removable.
- All rules live in `src/components/_editor.scss` (previously an empty stub);
  responsibility: "editor focus chain".

## Out of scope

Glowing headings/links (dilutes glow back into decoration), motion (never), chrome
changes (shipped), reading-view caret concerns (no caret in reading view; inline
title + selection apply in both views and use mode-independent hooks).
