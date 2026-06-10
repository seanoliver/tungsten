# Tungsten App Chrome — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use executing-plans to implement this plan task-by-task.

**Goal:** Style the full frame around the editor — sidebars/nav, tab headers, ribbon, status bar — per `docs/plans/2026-06-09-app-chrome-design.md`.

**Architecture:** All chrome styling lives in `src/components/_sidebar.scss`. Variable-first: Obsidian's built-in chrome variables (`--nav-item-*`, `--tab-*`, `--divider-color`, `--status-bar-*`) set under `.theme-dark`, consuming tokens from `_tokens.scss`. Surgical custom selectors only where no variable reaches (ribbon icon colors, status-bar font).

**Tech Stack:** Dart Sass; Obsidian CSS variables. **Every variable name below was verified against the installed app bundle** (`grep -a` on `/Applications/Obsidian.app/Contents/Resources/obsidian.asar`, 2026-06-09) — do not introduce new variable names without verifying the same way.

> **Verification model (read first):** No unit tests. For every task, "verify" means: (a) `npm run build` compiles clean, and (b) Sean visually confirms in the test vault — chrome renders the same regardless of Live Preview/reading mode, so the LP/reading dual-check does NOT apply here. For live tuning, run `npm run dev` (writes the snippet into the test vault) before starting. Each task ends with a commit.

---

## Task 1: Panels, dividers, and the chrome variable block

**Files:**
- Modify: `src/components/_sidebar.scss` (currently a 1-line stub)

**Step 1: Replace the stub with the chrome scaffold + panel/divider variables**

```scss
// App chrome — sidebars, nav, tabs, ribbon, status bar.
// The chrome is a quiet warm frame: faint text, no fills, amber only for
// "you are here" and hover. Depth from surface elevations, not borders.
// All Obsidian variable names verified against the app bundle (see plan doc).
@use '../tokens';

.theme-dark {
  // Panels & dividers ------------------------------------------------------
  // Sidebars already sit on --background-secondary (wired in _dark.scss).
  // Divider between panes: warm border at half strength — present, not drawn-on.
  --divider-color: #{rgba(tokens.$border, 0.5)};
}
```

**Step 2: Build**

Run: `npm run build`
Expected: compiles, no errors; `theme.css` contains the `--divider-color` line with an `rgba(66, 58, 48, 0.5)` value.

**Step 3 (Sean, manual): Visual verify**

In the test vault: the vertical line between sidebar and editor (and between split panes) should be a *fainter* warm line than before — visible but quiet.

**Step 4: Commit**

```bash
git add src/components/_sidebar.scss theme.css
git commit -m "style: chrome scaffold — soft warm pane dividers"
```

---

## Task 2: File explorer / nav panels

**Files:**
- Modify: `src/components/_sidebar.scss`

**Step 1: Add nav variables inside the existing `.theme-dark` block**

```scss
  // File explorer / nav ----------------------------------------------------
  // Compact, terminal-like rows. Active file = amber text, no fill.
  --nav-item-size: 13px;
  --nav-item-padding: 2px 8px;
  --nav-item-color: #{tokens.$text-muted};
  --nav-item-color-hover: #{tokens.$text-normal};
  --nav-item-background-hover: #{tokens.$bg-surface-2};
  --nav-item-color-active: #{tokens.$accent};
  --nav-item-background-active: transparent;
  --nav-collapse-icon-color: #{tokens.$text-faint};
  --nav-indentation-guide-color: #{rgba(tokens.$border, 0.5)};
  --nav-heading-color: #{tokens.$text-faint};
```

**Step 2: Add the surgical rules after the `.theme-dark` block** (files fainter than folders — no variable distinguishes them)

```scss
// Files read slightly fainter than their folders; hover/active still win
// because those variables target the same custom property with higher specificity
// inside Obsidian's own rules.
.theme-dark .nav-file-title {
  color: var(--text-muted);
}
```

> Note: start with the variables only and check whether folder/file contrast already
> feels right; only keep the `.nav-file-title` rule if Sean wants the extra step. YAGNI.

**Step 3: Build**

Run: `npm run build`
Expected: clean compile.

**Step 4 (Sean, manual): Visual verify**

File explorer: rows tighter and smaller (13px), folder/file text muted parchment, chevrons faint. Hover a row → faint warm tint + brighter text. The open file → amber text, **no** background pill. Section headings ("Files", tag pane headings) faint.

**Step 5: Commit**

```bash
git add src/components/_sidebar.scss theme.css
git commit -m "style: compact warm nav — amber active file, quiet hover"
```

---

## Task 3: Tab headers

**Files:**
- Modify: `src/components/_sidebar.scss`

**Step 1: Add tab variables inside the `.theme-dark` block**

```scss
  // Tab headers --------------------------------------------------------------
  // Inactive tabs recede into the panel surface; the active tab is "lit":
  // amber text + editor-background fill so it reads as connected to the page.
  --tab-container-background: #{tokens.$bg-surface-1};
  --tab-background-active: #{tokens.$bg-base};
  --tab-text-color: #{tokens.$text-faint};
  --tab-text-color-active: #{tokens.$text-muted};
  --tab-text-color-focused: #{tokens.$text-faint};
  --tab-text-color-focused-active: #{tokens.$text-muted};
  --tab-text-color-focused-active-current: #{tokens.$accent};
  --tab-divider-color: #{rgba(tokens.$border, 0.5)};
  --tab-font-size: 13px;
```

**Step 2: Build**

Run: `npm run build`
Expected: clean compile.

**Step 3 (Sean, manual): Visual verify**

Open 3+ tabs. Active tab: amber title, background matches the editor (looks attached to the page). Inactive tabs: faint text on the darker strip. Click into another window/pane: the previously-active tab drops to muted (unfocused state). Sidebar tab icons follow the same logic.

**Step 4: Commit**

```bash
git add src/components/_sidebar.scss theme.css
git commit -m "style: lit active tab — amber on editor surface, faint inactive"
```

---

## Task 4: Ribbon

**Files:**
- Modify: `src/components/_sidebar.scss`

**Step 1: Add the ribbon background variable inside `.theme-dark`**

```scss
  // Ribbon -------------------------------------------------------------------
  --ribbon-background: #{tokens.$bg-surface-1};
```

**Step 2: Add scoped icon-color rules after the `.theme-dark` block**

Do NOT set the global `--icon-color` variables — they'd mute icons app-wide (search,
view headers, settings). Scope to the ribbon:

```scss
// Ribbon icons: faint by default, amber when hovered/active.
.theme-dark .side-dock-ribbon-action {
  color: var(--text-faint);

  &:hover {
    color: var(--text-accent);
  }
}
```

**Step 3: Build**

Run: `npm run build`
Expected: clean compile.

**Step 4 (Sean, manual): Visual verify**

Ribbon strip matches the sidebar surface (no separate band). Icons faint warm gray; hovering one turns it amber. Icons elsewhere (view header, search input) unchanged.

**Step 5: Commit**

```bash
git add src/components/_sidebar.scss theme.css
git commit -m "style: quiet ribbon — faint icons, amber hover"
```

---

## Task 5: Status bar

**Files:**
- Modify: `src/components/_sidebar.scss`

**Step 1: Add status-bar variables inside `.theme-dark`**

```scss
  // Status bar -----------------------------------------------------------------
  // The one chrome surface in the CODE font — terminal status line.
  --status-bar-background: #{tokens.$bg-base};
  --status-bar-text-color: #{tokens.$text-faint};
  --status-bar-border-color: #{rgba(tokens.$border, 0.5)};
  --status-bar-font-size: 11px;
```

**Step 2: Add the font rule after the `.theme-dark` block** (no variable for status-bar font family)

```scss
// Terminal status line: true monospace, unlike the duospaced UI.
.status-bar {
  font-family: var(--font-monospace);
}
```

**Step 3: Build**

Run: `npm run build`
Expected: clean compile.

**Step 4 (Sean, manual): Visual verify**

Bottom-right status bar: small mono text (word count, backlink count), faint warm gray, soft border, background blends with the editor base.

**Step 5: Commit**

```bash
git add src/components/_sidebar.scss theme.css
git commit -m "style: terminal status bar — faint mono on base"
```

---

## Task 6: Full-chrome QA sweep + design-doc check-off

**Step 1 (Sean, manual): Sweep**

With `qa/kitchen-sink.md` open: check explorer (active/hover/collapse), 3+ tabs (focused + unfocused window), ribbon hover, status bar, both sidebars toggled open/closed, a horizontal split. Tune any hex/size that feels off **in `_tokens.scss` or `_sidebar.scss`**, rebuild, re-check.

**Step 2: Commit any tuning**

```bash
git add -A src/ theme.css
git commit -m "style: chrome tuning pass after QA sweep"
```

(Skip if no tuning was needed.)

---

## Done criteria

- `npm run build` clean; `theme.css` committed at every step.
- Chrome reads as a quiet warm frame: faint text, amber only on active/hover.
- No global icon or font regressions outside the chrome (spot-check editor + settings modal).
- All five surfaces from the design doc covered in scoped commits.
