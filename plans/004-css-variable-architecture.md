# Plan 004: Route component colors through CSS variables (unblock light mode)

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat 8a88bfa..HEAD -- src/_dark.scss src/_base.scss src/components/_headings.scss src/components/_code.scss src/components/_tables.scss src/components/_checklists.scss`
> Plan 003 is EXPECTED to have landed first (it adds `$bg-surface-3` and reshapes
> the tag chip) — that drift is fine. Any OTHER mismatch with the "Current
> state" excerpts is a STOP condition.

## Status

- **Priority**: P1
- **Effort**: M
- **Risk**: MED
- **Depends on**: plans/003-single-source-repeated-values.md
- **Category**: tech-debt (architecture)
- **Planned at**: commit `8a88bfa`, 2026-06-12

## Why this matters

`CLAUDE.md` documents the architecture as: tokens in `_tokens.scss`, `_dark.scss` maps tokens onto CSS variables under `.theme-dark`, and "Component partials in `src/components/` consume `var(--...)`". The last part is currently false: `_base.scss`, `_headings.scss`, `_code.scss`, `_tables.scss`, and `_checklists.scss` interpolate dark-palette SCSS tokens **directly into rules that are not scoped to `.theme-dark`**. Consequence: the planned light mode (`_light.scss` is a committed stub; the design doc lists light mode as the first deferred follow-up) cannot work — a `.theme-light` vault would still get dark-tuned ambers, dark borders, and dark zebra striping on every one of those surfaces. This plan makes the documented architecture true: mode-dependent colors become CSS custom properties defined per theme class; components consume `var(--...)`. **No visual change in dark mode** — every variable resolves to the same value the literal had.

## Current state

- `src/_dark.scss` — the only place tokens currently become CSS variables:

```scss
.theme-dark {
  --background-primary:        #{tokens.$bg-base};
  --background-primary-alt:    #{tokens.$bg-surface-1};
  --background-secondary:      #{tokens.$bg-housing};
  --background-secondary-alt:  #{tokens.$bg-surface-2};
  --text-normal: #{tokens.$text-normal};
  --text-muted:  #{tokens.$text-muted};
  --text-faint:  #{tokens.$text-faint};
  --text-accent:        #{tokens.$accent};
  --interactive-accent: #{tokens.$accent};
  --background-modifier-border: #{tokens.$border};
  --font-text:       #{tokens.$font-prose};
  --font-interface:  #{tokens.$font-prose};
  --font-monospace:  #{tokens.$font-code};
}
```

- `src/_light.scss` — a one-line comment stub.
- Example of the problem (`src/components/_headings.scss:22-31`): heading colors set on **`body`** (mode-blind) with dark literals:

```scss
--h1-color: #{tokens.$accent};
--h2-color: #{tokens.$text-normal};
...
--heading-formatting: #{color.change(tokens.$text-faint, $alpha: 0.45)};
```

- Same pattern in `src/_base.scss` (inline marks, links, tags), `src/components/_code.scss` (the entire syntax palette + borders, plus `--code-background` set on `body` at line 6), `src/components/_tables.scss` (header rule + zebra), `src/components/_checklists.scss` (state fills).
- Already correct, leave alone: `src/components/_editor.scss` and `src/components/_sidebar.scss` (all color rules already inside `.theme-dark`), `src/components/_lists.scss` and `src/components/_ui.scss` (already consume `var(--...)`).
- Design-doc constraint to honor (from `docs/plans/2026-05-21-tungsten-obsidian-theme-design.md`): "Defined once in `_tokens.scss` as the single source of truth; dark mode (now) and light mode (later) both derive from it." Tokens stay; only their *consumption point* moves.
- Browser baseline: `manifest.json` has `minAppVersion: 1.5.0` (Electron/Chromium ≥ 120), so `color-mix()` is safe — it replaces the SCSS alpha-derivation (`rgba(...)` / `color.change(...)`) wherever the base color must come from a variable.
- Comment/code style: terse why-comments above rules; `#{tokens.$x}` interpolation. After this plan, components should read `var(--...)` with no interpolation.

## Commands you will need

| Purpose | Command | Expected on success |
|---------|---------|---------------------|
| Install | `npm install` | exit 0 |
| Build   | `npm run build` | exit 0 |
| Residue check | `grep -n 'tokens\.\$' src/_base.scss src/components/_headings.scss src/components/_code.scss src/components/_tables.scss src/components/_checklists.scss` | only the allowed exceptions listed in Done criteria |

## Scope

**In scope** (the only files you should modify):
- `src/_dark.scss` (add the new variable definitions)
- `src/_base.scss`
- `src/components/_headings.scss`
- `src/components/_code.scss`
- `src/components/_tables.scss`
- `src/components/_checklists.scss`
- `theme.css` (rebuilt artifact)

**Out of scope** (do NOT touch):
- `src/_light.scss` — writing the light palette is a separate, future effort; this plan only makes it *possible*.
- `src/components/_editor.scss`, `src/components/_sidebar.scss` — already `.theme-dark`-scoped; a light mode adds its own blocks.
- `src/components/_callouts.scss` — its `--callout-color` triplets are a deliberate mode-agnostic muted palette; revisit only when light mode is actually built.
- `src/components/_lists.scss`, `src/components/_ui.scss` — already variable-based.
- The checklist `$secondary` map colors and the SVG `$glyph-ink` (CSS `var()` cannot reach inside a `url(data:...)` string — the ink must stay compile-time; the dark ink also reads correctly on the colored boxes in either mode).
- `src/_tokens.scss` — no token value changes.

## Git workflow

- Branch: `advisor/004-css-variable-architecture`.
- One commit per step (steps are per-file and independently verifiable); message style matching the repo, e.g. `refactor: headings consume CSS vars — light-mode-ready`.
- Do NOT push (no remote) or open a PR.

## Steps

### Step 1: Define the Tungsten-specific variables in `_dark.scss`

The existing Obsidian variables already cover `$accent` (`--text-accent`), the three text tones, `$border` (`--background-modifier-border`), and `$bg-surface-1` (`--background-primary-alt`). Add what's missing, inside the existing `.theme-dark` block:

```scss
  // Tungsten-specific roles — components consume these as var(--tungsten-*) so
  // a future .theme-light can remap the whole palette in one place.
  --tungsten-accent-2:     #{tokens.$accent-2};
  --tungsten-surface-3:    #{tokens.$bg-surface-3};
  --tungsten-syn-keyword:  #{tokens.$syn-keyword};
  --tungsten-syn-string:   #{tokens.$syn-string};
  --tungsten-syn-function: #{tokens.$syn-function};
  --tungsten-syn-constant: #{tokens.$syn-constant};
  --tungsten-syn-comment:  #{tokens.$syn-comment};

  // Code surface is mode-dependent — moved here from the body block in _code.scss.
  --code-background: #{tokens.$bg-surface-2};
```

(`$bg-surface-3` exists if plan 003 landed; if it doesn't exist, that's a STOP condition — plan 003 must go first.)

**Verify**: `npm run build` → exit 0. `grep -c "tungsten-" theme.css` → ≥ 7.

### Step 2: Convert `_headings.scss`

In the `body` block (lines 22–31), replace literals with variables — the `body` scope is now fine because the variables resolve per theme class:

| Current | Replace with |
|---|---|
| `--h1-color: #{tokens.$accent};` | `--h1-color: var(--text-accent);` |
| `--h2-color: #{tokens.$text-normal};` (and `--h3-color`) | `var(--text-normal)` |
| `--h4-color`, `--h5-color`: `#{tokens.$text-muted}` | `var(--text-muted)` |
| `--h6-color: #{tokens.$text-faint};` | `var(--text-faint)` |
| `--heading-formatting: #{color.change(tokens.$text-faint, $alpha: 0.45)};` | `--heading-formatting: color-mix(in srgb, var(--text-faint) 45%, transparent);` |

If `@use '../tokens'` / `@use 'sass:color'` become unused after this, remove them (sass warns on unused `@use` only via lint, but dead imports contradict repo tidiness).

**Verify**: `npm run build` → exit 0; `grep -n 'tokens\.\$' src/components/_headings.scss` → no matches.

### Step 3: Convert `_base.scss`

Replacements (same table discipline — alpha derivations become `color-mix(in srgb, var(--X) N%, transparent)` where N = old alpha × 100):

| Location (at `8a88bfa`) | Current value | Replace with |
|---|---|---|
| `:22` strong/cm-strong | `#{tokens.$accent}` | `var(--text-accent)` |
| `:28` em/cm-em | `#{tokens.$syn-constant}` | `var(--tungsten-syn-constant)` |
| `:35` bold-italic | `#{tokens.$accent-2}` | `var(--tungsten-accent-2)` |
| `:41` strike | `#{tokens.$text-faint}` | `var(--text-faint)` |
| `:46` mark/highlight bg | `color.change(tokens.$accent, $alpha: 0.18)` | `color-mix(in srgb, var(--text-accent) 18%, transparent)` |
| `:61` internal link color | `#{tokens.$accent}` | `var(--text-accent)` |
| `:65` underline color | alpha 0.4 of `$accent` | `color-mix(in srgb, var(--text-accent) 40%, transparent)` |
| `:69` hover underline | `#{tokens.$accent}` | `var(--text-accent)` |
| `:77` external link color | `#{tokens.$text-normal}` | `var(--text-normal)` |
| `:80` underline color | alpha 0.35 of `$text-normal` | `color-mix(in srgb, var(--text-normal) 35%, transparent)` |
| `:84` cm-url | `#{tokens.$text-faint}` | `var(--text-faint)` |
| `:88` hover underline | `#{tokens.$text-normal}` | `var(--text-normal)` |
| `:113` ↗ glyph color | `#{tokens.$text-faint}` | `var(--text-faint)` |
| `:122-124` unresolved link (×2) | `#{tokens.$text-faint}` | `var(--text-faint)` |
| `:135-136` `%tag-chip` bg + color | alpha 0.12 of `$syn-constant`; `$syn-constant` | `color-mix(in srgb, var(--tungsten-syn-constant) 12%, transparent)`; `var(--tungsten-syn-constant)` |
| `:150` tag hover bg | alpha 0.2 of `$syn-constant` | `color-mix(in srgb, var(--tungsten-syn-constant) 20%, transparent)` |

(If plan 003 landed, the Live Preview tag rule is already just `@extend %tag-chip; opacity; padding;` — nothing to convert there.)

**Verify**: `npm run build` → exit 0; `grep -n 'tokens\.\$' src/_base.scss` → no matches.

### Step 4: Convert `_code.scss`

- Remove `--code-background` from the `body` block (it moved to `.theme-dark` in step 1); keep `--code-size` on `body` (size is mode-agnostic). Update the comment accordingly.
- Replace every `#{tokens.$border}` (the `pre` border at `:20`, `%lang-chip` border at `:36`, both `.code-block-flair` border lines, and all seven occurrences inside the three `HyperMD-codeblock*` box-shadows, plus the inline-code border at `:98`) with `var(--background-modifier-border)`.
- `%lang-chip` background → `var(--tungsten-surface-3)` (plan 003 made it `tokens.$bg-surface-3`).
- `.cm-hmd-codeblock` color → `var(--text-muted)`.
- Syntax palette, both engines, same mapping:

| Token | Variable |
|---|---|
| `tokens.$syn-keyword` | `var(--tungsten-syn-keyword)` |
| `tokens.$syn-string` | `var(--tungsten-syn-string)` |
| `tokens.$syn-function` | `var(--tungsten-syn-function)` |
| `tokens.$syn-constant` | `var(--tungsten-syn-constant)` |
| `tokens.$syn-comment` | `var(--tungsten-syn-comment)` |
| `tokens.$text-muted` / `$text-faint` / `$text-normal` | `var(--text-muted)` / `var(--text-faint)` / `var(--text-normal)` |

**Verify**: `npm run build` → exit 0; `grep -n 'tokens\.\$' src/components/_code.scss` → no matches; `grep -n "code-background" src/components/_code.scss` → only `var(--code-background)` consumptions remain (definition gone).

### Step 5: Convert `_tables.scss` and `_checklists.scss`

- `_tables.scss`: `thead th` border `#{tokens.$border}` → `var(--background-modifier-border)`; zebra `#{tokens.$bg-surface-1}` → `var(--background-primary-alt)` (identical value — `_dark.scss` maps it).
- `_checklists.scss`: state fills only —
  - `[x]`/`[X]` background + border `#{tokens.$accent}` → `var(--text-accent)`
  - `[/]` gradient + border: `linear-gradient(135deg, var(--text-accent) 0 50%, transparent 50% 100%)`; border `var(--text-accent)`
  - `[-]` background-color + border `#{tokens.$text-faint}` → `var(--text-faint)`
  - `[>]`, `[!]` background + border `#{tokens.$accent-2}` → `var(--tungsten-accent-2)`
  - `[?]` background + border `#{tokens.$accent}` → `var(--text-accent)`
  - Do NOT touch `$glyph-ink`, the `icon()`/`lucide()` functions, or the `$secondary` map (out of scope — see Scope for why).

**Verify**: `npm run build` → exit 0; `grep -n 'tokens\.\$' src/components/_tables.scss` → no matches; `grep -n 'tokens\.\$' src/components/_checklists.scss` → matches ONLY on the `$glyph-ink` line (which derives from `tokens.$bg-base`).

### Step 6: Whole-theme consistency check

Every `--tungsten-*` consumed must be defined:

```
diff <(grep -o 'var(--tungsten-[a-z0-9-]*' theme.css | sort -u | sed 's/var(//') \
     <(grep -o '^\s*--tungsten-[a-z0-9-]*' theme.css | tr -d ' ' | sed 's/:$//' | sort -u)
```

**Verify**: the consumed set is a subset of the defined set (diff shows no `<`-only lines). Also `grep -c "color-mix" theme.css` → equals the number of conversions above (8).

## Test plan

No automated visual tests exist. The structural checks above plus Sean's visual pass are the acceptance:
- Sean: open `qa/kitchen-sink.md` in **Live Preview** and compare against a pre-change screenshot (or the live vault) — headings, bold/italic/highlight colors, internal/external/unresolved links, tag pills, full code blocks (TS/Python/JSON for the syntax palette), table header + zebra, and all seven primary task states must be pixel-identical to before.
- The one rendering-engine change is `rgba(...)` literals → `color-mix(...)`: identical in sRGB, but if ANY surface looks shifted, that's the first suspect — report it.

## Done criteria

ALL must hold:

- [ ] `npm run build` exits 0
- [ ] `grep -rn 'tokens\.\$' src/_base.scss src/components/_headings.scss src/components/_code.scss src/components/_tables.scss` → zero matches
- [ ] `grep -rn 'tokens\.\$' src/components/_checklists.scss` → only the `$glyph-ink` derivation line
- [ ] Step 6 variable-consistency diff is clean
- [ ] `CLAUDE.md`'s claim "Component partials in `src/components/` consume `var(--...)`" is now true without edits to `CLAUDE.md`
- [ ] `git status` shows no modified files outside the in-scope list
- [ ] `plans/README.md` status row updated

## STOP conditions

Stop and report back (do not improvise) if:

- `tokens.$bg-surface-3` / `tokens.$glow` don't exist — plan 003 hasn't landed; it must go first.
- Any current-state excerpt doesn't match the live code (beyond plan 003's documented reshaping).
- You find a color literal whose mapping to a variable is ambiguous (not in the tables above) — list it and stop rather than inventing a new variable.
- Converting a value would change its computed result in dark mode (e.g. a variable that maps to a *different* hex than the literal being replaced).

## Maintenance notes

- This is the prerequisite for light mode: `_light.scss` now only needs a `.theme-light` block mapping the same variable names to a light palette (plus its own `_editor`/`_sidebar`-equivalent chrome blocks). It also makes Style Settings support (deferred in the design doc) far cheaper — toggles can override `--tungsten-*` directly.
- Reviewer: scrutinize the eight `color-mix()` conversions and the `--code-background` relocation (dark-mode rendering must be unchanged); everything else is mechanical.
- Deferred deliberately: `_callouts.scss` triplets, the checklist `$secondary` identity colors, and the SVG glyph ink — revisit when light mode is actually designed.
