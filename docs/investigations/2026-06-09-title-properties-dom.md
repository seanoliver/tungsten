# Investigation: Inline title & properties DOM structure (LP + reading view)

**Date:** 2026-06-09
**Prompted by:** title-dedupe feature — first reading-view selector guess was wrong,
and Sean wanted properties to render below the note title.

## Context

The focus-chain work made the inline title the glowing "third link" (tab → file →
title). Notes whose body starts with an H1 duplicating the filename showed a doubled
title. The first dedupe attempt hid the *inline title* and promoted the H1 — which
worked in Live Preview but failed in reading view, and put the properties block
*above* the title on property'd notes.

## Key findings

Extracted from the installed app bundle (`grep -a -o '.\{100\}<needle>.\{60\}'
/Applications/Obsidian.app/Contents/Resources/obsidian.asar` — the asar is binary-ish
but greppable with `-a`; minified JS context around class-name string literals
reveals DOM construction):

1. **Reading view sizer structure.** `.markdown-preview-sizer` children, in order:
   - `.markdown-preview-pusher` — 1px spacer (`createDiv("markdown-preview-pusher")`)
   - `.mod-header.mod-ui` — a renderer *section* unshifted before all content
     (`addHeader()` → `el.addClass("mod-header","mod-ui")`); the `.inline-title`
     lives **inside** it, not as a direct sizer child. This is why
     `.markdown-preview-sizer > .inline-title + div` matched nothing.
   - `.mod-frontmatter.mod-ui` — the section wrapping `.metadata-container`
     (properties), when frontmatter exists.
   - One `div` per rendered block (`<div><h1>…</h1></div>`, `<div><p>…</p></div>`, …).
2. **Inline title precedes properties in both views.** In LP the `.inline-title`
   div sits above the editor content (and the properties widget); in reading view
   `.mod-header` precedes `.mod-frontmatter`. So "title above properties" is the
   *native* order whenever the inline title is the title.
3. **LP first-line targeting.** The properties widget is not a `.cm-line`, so
   `.cm-content > .HyperMD-header-1:nth-child(1 of .cm-line)` correctly identifies
   a leading H1 even on notes with frontmatter (confirmed by the dedupe firing on
   the kitchen-sink note, which has properties).
4. **No `el-h1` block classes** in this Obsidian build (1.x as of 2026-06) —
   reading-view block wrappers are bare `div`s; structural selectors must lean on
   the named sections (`.mod-header`, `.mod-frontmatter`, `.markdown-preview-pusher`).

## How the final dedupe works (title-first)

The inline title is always THE title. A leading body H1 is treated as a duplicate
and hidden in both views:

- LP/source: `display: none` on the first `.cm-line.HyperMD-header-1`.
- Reading: `display: none` on the sizer child immediately following
  `:is(.mod-header, .mod-frontmatter)` when it wraps an `<h1>`.

Properties therefore land below the (glowing) title with no reordering tricks —
the native DOM order already does it.

## Gotchas

- **CSS cannot compare text.** "Hide when H1 equals filename" is unimplementable in
  a theme; the structural rule hides ANY leading H1, including ones that differ
  from the filename. Exact matching needs a plugin.
- **Hidden-but-real line in LP.** The hidden H1 line still exists in the document;
  the caret can land in it invisibly (arrow-up past properties) and typing edits
  invisible text. If CodeMirror layout glitches (scroll jumps, ghost gaps), delete
  the LP rule — the cost is the doubled title returning.
- **CM virtualization.** Structural `:first-line` logic only holds while the top of
  the note is rendered; fine in practice because the title region is only visible
  at the top.
- **`grep -c` on the asar without `-a` silently returns no matches** — it's treated
  as binary. Always `grep -a`.

## References

- `src/components/_editor.scss` — the dedupe rules.
- `docs/plans/2026-06-09-editor-focus-chain-design.md` — parent feature.
- Asar needles used: `inline-title`, `mod-header`, `metadata-container`,
  `mod-frontmatter`, `markdown-preview-pusher`.
