# Plan 003: Single-source the repeated values (glow, glyph ink, chip surface, tag chip)

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat 8a88bfa..HEAD -- src/_tokens.scss src/_base.scss src/components/_editor.scss src/components/_sidebar.scss src/components/_checklists.scss src/components/_code.scss`
> If any in-scope file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P2
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none (but land BEFORE plan 004, which builds on the new tokens)
- **Category**: tech-debt
- **Planned at**: commit `8a88bfa`, 2026-06-12

## Why this matters

`src/_tokens.scss` is documented (in `CLAUDE.md`) as the single source of truth, but four values currently live outside it in duplicated or restated form. The worst is the amber glow halo — the theme's signature "this is the live thing" effect — written as a literal in **three** places with a comment that says "keep values in sync". Tuning the glow (a likely tweak in a theme that iterates by eyeballing renders) means hunting three files; missing one diverges silently. This plan moves each value to one definition with **zero rendering change**, verified by diffing the compiled output.

## Current state

Relevant files and the duplications:

1. **Glow halo** — the identical `text-shadow` literal in three rules:
   - `src/components/_editor.scss:18-21`:
     ```scss
     // Same halo as the active tab/file (see _sidebar.scss) — keep values in sync.
     .theme-dark .inline-title {
       text-shadow: 0 0 8px #{rgba(tokens.$accent, 0.45)};
     }
     ```
   - `src/components/_sidebar.scss:85-87` (active tab title) and `src/components/_sidebar.scss:89-90` (active file in the explorer) — both `text-shadow: 0 0 8px #{rgba(tokens.$accent, 0.45)};`

2. **Glyph ink** — `src/components/_checklists.scss:6` restates the `$bg-base` hex as a string (it's URL-encoded into inline SVGs as `%23#{$glyph-ink}`):
   ```scss
   $glyph-ink: "1a1714";
   ```
   `src/_tokens.scss:4` has `$bg-base: #1a1714;` — if `$bg-base` is ever retuned, checkbox glyphs silently keep the old ink.

3. **Chip surface** — `src/components/_code.scss:34`, inside `%lang-chip`:
   ```scss
   background: #332d26; // slightly lighter than the code surface so the chip stands out
   ```
   The tokens file has surfaces `$bg-surface-1`/`$bg-surface-2` but this third elevation is inline-only.

4. **Tag chip written twice** — `src/_base.scss:134-141` defines `%tag-chip` (used by reading view via `@extend` at line 145) while the Live Preview rule at `src/_base.scss:156-164` repeats the same five declarations literally:
   ```scss
   .cm-hashtag.cm-meta {
     background-color: #{color.change(tokens.$syn-constant, $alpha: 0.12)};
     color: #{tokens.$syn-constant};
     font-size: 0.85em;
     font-weight: 500;
     letter-spacing: 0.04em;
     opacity: 1; // override .cm-formatting's typical opacity-dimming on the `#` span
     padding: 0.1em 0;
   }
   ```

Also in scope, a stale comment (audit finding #5): `src/components/_code.scss:3-8` says `--code-size` "keeps block + inline code the same (smaller) size across both modes", but `src/components/_code.scss:95-102` overrides inline code to `font-size: 0.9em`. The *rendering* (blocks 0.8em, inline 0.9em) is presumed intentional — fix the comment, not the sizes.

Convention notes:
- Tokens are SCSS variables in `src/_tokens.scss`, consumed via `@use 'tokens'` / `@use '../tokens'` and `#{tokens.$name}` interpolation. Match that.
- Comment style: terse, explains the *why*, sits above the rule. Match the density you see in the excerpts.

## Commands you will need

| Purpose | Command | Expected on success |
|---------|---------|---------------------|
| Install | `npm install` | exit 0 |
| Build   | `npm run build` | exit 0 |
| Output-equivalence snapshot | `cp theme.css /tmp/theme-before.css` (run BEFORE any edit) | file copied |
| Output diff | `diff /tmp/theme-before.css theme.css` | see per-step expectations |

## Scope

**In scope** (the only files you should modify):
- `src/_tokens.scss`
- `src/_base.scss`
- `src/components/_editor.scss`
- `src/components/_sidebar.scss`
- `src/components/_checklists.scss`
- `src/components/_code.scss`
- `theme.css` (rebuilt artifact only — never hand-edited)

**Out of scope** (do NOT touch):
- The fifteen hardcoded colors in the `$secondary` checklist map (`_checklists.scss:104-120`) — they are deliberate per-state identity colors, not palette tokens.
- The `rgba()` vs `color.change()` idiom split — explicitly rejected as churn (see `plans/README.md`).
- Any value change. This plan is a pure refactor: same pixels before and after.

## Git workflow

- Branch: `advisor/003-single-source-values`.
- One commit per step or one squashed commit; message style matching the repo, e.g. `refactor: single-source glow, glyph ink, chip surface, tag chip`.
- Do NOT push (no remote) or open a PR.

## Steps

### Step 0: Snapshot the current output

`npm run build && cp theme.css /tmp/theme-before.css`

**Verify**: `diff /tmp/theme-before.css theme.css` → empty (sanity).

### Step 1: Tokenize the glow

In `src/_tokens.scss`, after the Accents section (line 21), add:

```scss
// Glow halo — "this is the live thing". Used by the active tab, active file,
// and inline title; tune it here, never inline.
$glow: 0 0 8px rgba($accent, 0.45);
```

Replace the three literals:
- `src/components/_editor.scss:20` → `text-shadow: #{tokens.$glow};` and delete the "keep values in sync" half of the comment (keep the cross-reference to `_sidebar.scss` if you like, but the sync obligation is gone).
- `src/components/_sidebar.scss:86` and `:90` → `text-shadow: #{tokens.$glow};`

**Verify**: `npm run build && diff /tmp/theme-before.css theme.css` → empty diff (the token interpolates to the identical `0 0 8px rgba(217, 154, 78, 0.45)`).

### Step 2: Derive the glyph ink from `$bg-base`

In `src/components/_checklists.scss`, add `@use 'sass:string';` next to the existing `@use` lines, and replace line 6:

```scss
// Deep warm ink for glyphs — $bg-base without the leading '#', because it gets
// URL-encoded into inline SVG as %23<hex>. Derived so a $bg-base retune follows.
$glyph-ink: string.slice("#{tokens.$bg-base}", 2);
```

**Verify**: `npm run build && diff /tmp/theme-before.css theme.css` → empty diff. Also `grep -c "%231a1714" theme.css` → same count as in `/tmp/theme-before.css` (`grep -c "%231a1714" /tmp/theme-before.css`).

### Step 3: Tokenize the chip surface

In `src/_tokens.scss`, after `$bg-surface-2`, add:

```scss
$bg-surface-3: #332d26; // chip/badge surface — one step above surface-2
```

In `src/components/_code.scss:34`, replace the literal:

```scss
background: #{tokens.$bg-surface-3}; // slightly lighter than the code surface so the chip stands out
```

**Verify**: `npm run build && diff /tmp/theme-before.css theme.css` → empty diff.

### Step 4: Deduplicate the tag chip

In `src/_base.scss`, rewrite the Live Preview tag rule (`:156-164`) to extend the placeholder instead of repeating it:

```scss
.cm-hashtag.cm-meta {
  @extend %tag-chip;
  opacity: 1; // override .cm-formatting's typical opacity-dimming on the `#` span
  padding: 0.1em 0;
}
```

Keep the explanatory comment block above it unchanged.

**This step changes the compiled CSS shape** (the `.cm-hashtag.cm-meta` selector joins the `%tag-chip` extend group earlier in the file, and the five duplicated declarations disappear from the later rule). That is expected and correct — specificity is unchanged (`0,2,0`) and no other rule in the theme competes for these properties.

**Verify**: `npm run build`, then:
- `diff /tmp/theme-before.css theme.css` → diff confined to the tag-chip rules (the `%tag-chip` group selector now includes `.cm-hashtag.cm-meta`; the later rule shrank to `opacity` + `padding`). Nothing else in the diff.
- `grep -n "cm-hashtag.cm-meta" theme.css` → appears at least twice: once in the shared chip rule, once in the opacity/padding rule.

### Step 5: Correct the stale `--code-size` comment

In `src/components/_code.scss:3-4`, replace the comment:

```scss
// Warm surface for all code (drives reading-view <pre> and Live Preview code lines).
// --code-size sizes code BLOCKS (0.8em); inline code is deliberately a touch larger
// (0.9em chip, set below) so it doesn't disappear inside prose.
```

**Verify**: `npm run build && git diff theme.css` after this step shows no change vs step 4's output (comments don't compile).

## Test plan

No test framework (CSS theme). The output-equivalence diff in steps 1–3 and 5 (byte-identical `theme.css`) plus the bounded diff in step 4 *are* the tests. Final visual confirmation belongs to Sean: in Live Preview, check (a) the glow on active tab / active file / inline title is unchanged, (b) checkbox glyphs unchanged, (c) the code-block language chip unchanged, (d) a `#tag` still renders as one continuous mauve pill.

## Done criteria

ALL must hold:

- [ ] `npm run build` exits 0
- [ ] `grep -rn "0 0 8px" src/` → only `src/_tokens.scss` (one definition)
- [ ] `grep -rn '"1a1714"' src/` → no matches
- [ ] `grep -rn "#332d26" src/` → only `src/_tokens.scss`
- [ ] `diff /tmp/theme-before.css theme.css` shows ONLY the step-4 tag-chip reshaping
- [ ] `git status` shows no modified files outside the in-scope list
- [ ] `plans/README.md` status row updated

## STOP conditions

Stop and report back (do not improvise) if:

- Any of steps 1–3 produces a NON-empty `theme.css` diff — the refactor isn't value-preserving; do not rationalize the diff.
- `string.slice("#{tokens.$bg-base}", 2)` doesn't yield `1a1714` (check by temporarily adding `/* #{$glyph-ink} */` and inspecting output, then removing it).
- Step 4's diff touches any rule other than the two tag-chip rules.
- The "Current state" excerpts don't match the live code.

## Maintenance notes

- Plan 004 converts many token *consumptions* to CSS custom properties; it assumes `$glow` and `$bg-surface-3` exist (it maps them to `--tungsten-*` vars). Land this plan first.
- Reviewer: the only thing worth scrutiny is step 4 — confirm in Obsidian that Live Preview tag pills still out-specify Obsidian's `.cm-formatting` dimming (the `opacity: 1` must survive).
- Deferred deliberately: unifying `rgba()`/`color.change()` idioms (cosmetic), tokenizing the `$secondary` checklist colors (they're identities, not palette).
