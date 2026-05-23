# Code block syntax highlighting: two engines, two class systems

**Date:** 2026-05-22
**Prompted by:** Reading view and Live Preview rendered the same code block with
different syntax colors; reconciling them took several wrong turns.

## Context

Tungsten styles fenced code blocks in both render paths. The syntax highlighting
looked noticeably different between reading view and Live Preview, and attempts to
unify it via Obsidian's `--code-*` CSS variables made things worse (one mode went
flat while the other lit up). This documents how Obsidian highlights code so we don't
relearn it.

## Key findings

- **Obsidian uses two completely different syntax highlighters:**
  - **Reading view → Prism.js**, emitting `.token.*` classes (`.token.keyword`,
    `.token.property`, `.token.string`, `.token.punctuation`, `.token.boolean`, …).
  - **Live Preview / editor → CodeMirror** (legacy language modes), emitting `.cm-*`
    classes (`.cm-keyword`, `.cm-property`, `.cm-string`, `.cm-def`, `.cm-atom`, …).
- **Prism tokenizes more finely than CodeMirror.** They split the same code into
  different categories, so perfect parity is impossible — CodeMirror leaves some things
  uncolored that Prism distinguishes.
- **`--code-*` variables are NOT a reliable single source of truth here.** They drive
  CodeMirror inconsistently, and Obsidian *redefines* `--code-*` within the reading-view
  scope, so a `body`-level value set for the theme does not reach reading-view Prism.
  Result: theming via the variables lit up Live Preview but left reading view flat.
- **The robust approach is literal palette values mapped to BOTH engines** —
  `.token.*` for reading, `.cm-*` for Live Preview — using the same color tokens.

## How it works (current implementation)

`src/components/_code.scss`:
- Each token category gets the same literal color in both engines (keyword→clay,
  string→olive, function/type→gold, number/boolean/constant→mauve, comment→muted
  italic, property→neutral, operator→muted, punctuation→faint).
- **Order matters in Live Preview:** a JSON key is classed as *both* `.cm-property`
  and `.cm-string`. Put the `.cm-property` rule *after* `.cm-string` so the neutral
  property color wins — matching how reading-view Prism paints the key (`.token.property`).
- Plain (non-tokenized) code text in Live Preview lives in `.cm-hmd-codeblock` spans;
  color that span directly to dim it.

## Gotchas

- Don't try to theme reading-view Prism through `--code-*`; map `.token.*` literals.
- The Live Preview language label is a real element, `.code-block-flair`
  (`contenteditable="false"`), safe to restyle/position.
- Live Preview code blocks have **no wrapper** — each line is a `.cm-line` with
  `HyperMD-codeblock` + `HyperMD-codeblock-bg` (and `-begin`/`-end` on the fence lines).
  Obsidian paints the per-line background *over* a plain CSS border, so the box border
  must be drawn with **inset `box-shadow`** to sit on top.

## References

- `src/components/_code.scss`
- Commits `37e2880`, `abf355c`
