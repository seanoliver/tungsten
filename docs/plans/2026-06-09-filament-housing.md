# Tungsten Filament & Housing — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use executing-plans to implement this plan task-by-task.

**Goal:** Invert chrome elevations (dark housing, lit editor) and add the glow/terminal signatures per `docs/plans/2026-06-09-filament-housing-design.md`.

**Architecture:** New `$bg-housing` token; `_dark.scss` re-points `--background-secondary`; everything else lands in `src/components/_sidebar.scss` (chrome variables + surgical selectors). Static only — no transitions/animations.

**Tech Stack:** Dart Sass; Obsidian CSS variables + DOM classes. All variable names and DOM class names verified against `/Applications/Obsidian.app/Contents/Resources/obsidian.asar` (`grep -a`, 2026-06-09): `workspace-tab-header`, `workspace-tab-header-inner-title`, `mod-active`, `is-active`, `nav-file-title`, `nav-file-title-content`, `side-dock-ribbon-action`, `status-bar-item`.

> **Verification model:** no unit tests; "verify" = `npm run build` clean + Sean eyeballs the test vault. Chrome is mode-independent (no LP/reading dual check). Commit per task.

---

## Task 1: Housing token + elevation inversion

**Files:**
- Modify: `src/_tokens.scss`
- Modify: `src/_dark.scss`
- Modify: `src/components/_sidebar.scss`

**Step 1: Add the housing token to `_tokens.scss`** (after `$bg-surface-2`)

```scss
// Chrome housing — darker than $bg-base so the editor reads as the lit surface.
$bg-housing:   #141110;
```

**Step 2: Re-point sidebars in `_dark.scss`**

```scss
  --background-secondary:      #{tokens.$bg-housing};
```

(`--background-secondary-alt` stays `$bg-surface-2` — kbd keycaps depend on it.
`--code-background` is pinned to `$bg-surface-2` in `_code.scss`; unaffected.)

**Step 3: Update chrome surfaces + hover in `_sidebar.scss`**

- `--nav-item-background-hover: #{tokens.$bg-base};` (was surface-2 — hover now raises toward the light)
- `--tab-container-background: #{tokens.$bg-housing};`
- `--tab-background-active: #{tokens.$bg-base};` (unchanged value, now contrasts harder)
- `--ribbon-background: #{tokens.$bg-housing};`
- `--status-bar-background: #{tokens.$bg-housing};`

**Step 4: Build** — `npm run build`, clean compile, `theme.css` shows `#141110`.

**Step 5 (Sean, manual): Visual verify — the risky step.** Chrome should now be
darker than the editor everywhere. Spot-check cross-effects: settings modal, search
panel, popovers/menus (they consume `--background-secondary` family) — dark is fine,
broken/unreadable is not.

**Step 6: Commit**

```bash
git add src/_tokens.scss src/_dark.scss src/components/_sidebar.scss theme.css
git commit -m "feat: elevation inversion — dark housing chrome, lit editor"
```

---

## Task 2: Glow on actives

**Files:**
- Modify: `src/components/_sidebar.scss` (after the `.theme-dark` variable block)

**Step 1: Add glow rules**

```scss
// Glow = "this is the live thing". Exactly two glowing elements, ever:
// the active tab title and the active file. Static — no transitions.
.theme-dark .workspace-tab-header.mod-active .workspace-tab-header-inner-title {
  text-shadow: 0 0 8px #{rgba(tokens.$accent, 0.45)};
}

.theme-dark .nav-file-title.is-active .nav-file-title-content {
  text-shadow: 0 0 8px #{rgba(tokens.$accent, 0.45)};
}

// Ribbon icons are SVG — text-shadow is inert; drop-shadow does the same job.
.theme-dark .side-dock-ribbon-action:hover {
  filter: drop-shadow(0 0 6px #{rgba(tokens.$accent, 0.5)});
}
```

**Step 2: Build** — clean compile.

**Step 3 (Sean, manual):** active tab title and active file halo softly amber;
hovered ribbon icon glows. Inactive tabs/files: no glow.

**Step 4: Commit**

```bash
git add src/components/_sidebar.scss theme.css
git commit -m "feat: amber glow on active tab, active file, ribbon hover"
```

---

## Task 3: Prompt marker on the active file

**Files:**
- Modify: `src/components/_sidebar.scss`

**Step 1: Add the marker**

```scss
// Shell-prompt marker: the explorer's cursor is parked at the open file.
.theme-dark .nav-file-title.is-active .nav-file-title-content::before {
  content: '\276F  '; // ❯
  color: var(--text-accent);
  font-family: var(--font-monospace);
}
```

**Step 2: Build** — clean compile.

**Step 3 (Sean, manual):** active file shows `❯ ` in amber before the name; row text
shifts right slightly (intended — it's a prompt). Check a deeply nested file too.

**Step 4: Commit**

```bash
git add src/components/_sidebar.scss theme.css
git commit -m "feat: prompt marker on active file"
```

---

## Task 4: tmux status line segment

**Files:**
- Modify: `src/components/_sidebar.scss`

**Step 1: Add the amber segment**

```scss
// tmux-style status line: solid amber block segment at the left end.
.theme-dark .status-bar::before {
  content: '\276F'; // ❯
  display: flex;
  align-items: center;
  padding: 0 8px;
  margin-right: 4px;
  background: var(--text-accent);
  color: #{tokens.$bg-housing};
  font-weight: 600;
  align-self: stretch;
}
```

> `.status-bar` is a flex row of `.status-bar-item`s; `::before` becomes the first
> flex child. If `align-self: stretch` doesn't fill the bar height, fall back to
> `margin: calc(var(--size-2-2) * -1) 4px calc(var(--size-2-2) * -1) calc(var(--size-4-2) * -1)`
> style negative margins — tune live with `npm run dev`.

**Step 2: Build** — clean compile.

**Step 3 (Sean, manual):** bottom bar reads as a tmux status line — solid amber
block with dark `❯` at the left, faint mono items after it.

**Step 4: Commit**

```bash
git add src/components/_sidebar.scss theme.css
git commit -m "feat: tmux-style status line with amber segment"
```

---

## Task 5: QA sweep + tuning

**Step 1 (Sean, manual):** full sweep — explorer (glow + prompt at several depths),
3+ tabs focused/unfocused, ribbon hover, status bar, settings modal, search panel,
menus/popovers. Tune intensities (glow radius/alpha, housing hex) in tokens or
`_sidebar.scss`.

**Step 2: Commit tuning** (skip if none)

```bash
git add -A src/ theme.css && git commit -m "style: filament & housing tuning pass"
```

## Done criteria

- Chrome darker than editor everywhere; editor reads as the lit pane.
- Exactly two static glows + ribbon hover glow. No animation anywhere.
- Prompt marker + tmux segment render correctly.
- No regressions in modals/popovers/code blocks/kbd.
