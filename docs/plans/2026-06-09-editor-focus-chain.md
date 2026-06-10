# Tungsten Editor Focus Chain — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use executing-plans to implement this plan task-by-task.

**Goal:** Continue the chrome's focus language into the editor (inline-title glow, amber caret, faint active-line tint, amber selection) per `docs/plans/2026-06-09-editor-focus-chain-design.md`.

**Architecture:** Everything in `src/components/_editor.scss` (currently an empty stub). Variables (`--inline-title-color`, `--caret-color`, `--text-selection`) under `.theme-dark`; two surgical selectors (`.inline-title` glow, active-line tint). No new tokens.

**Tech Stack:** Dart Sass. Hooks verified against the app bundle 2026-06-09: `--inline-title-color`, `--caret-color` (consumed as `caret-color: var(--caret-color)`), `--text-selection`, `.inline-title`, `.cm-active`, `.cm-activeLine`.

> **Verification model:** `npm run build` clean + Sean's eyeball. Caret/active line are Live-Preview/source-mode surfaces (no caret exists in reading view); inline title and selection must be checked in BOTH Live Preview and reading view per the project's core rule.

---

## Task 1: The focus chain

**Files:**
- Modify: `src/components/_editor.scss` (replace stub)

**Step 1: Write the component**

```scss
// Editor focus chain — continues the chrome's "live thing" language into the
// editor, ending at the caret. Glow is reserved for the live note's NAME
// (tab/file/inline title); deeper links are amber TINT, never glow.
@use '../tokens';
@use 'sass:color';

.theme-dark {
  // The note's name: third voice in the tab/file/title rhyme.
  --inline-title-color: #{tokens.$accent};

  // The caret is the filament's tip. Obsidian consumes this variable directly.
  --caret-color: #{tokens.$accent};

  // Selection: amber, replacing the stock blue-gray (the last cold color here).
  --text-selection: #{color.change(tokens.$accent, $alpha: 0.2)};
}

// Same halo as the active tab/file (see _sidebar.scss) — keep values in sync.
.theme-dark .inline-title {
  text-shadow: 0 0 8px #{rgba(tokens.$accent, 0.45)};
}

// The lit line within the lit pane. Tint sits far below the 18% ==highlight==.
// .cm-activeLine is CM6's class; Obsidian LP lines also carry .cm-active.
.theme-dark :is(.cm-line.cm-active, .cm-activeLine) {
  background: #{color.change(tokens.$accent, $alpha: 0.04)};
}
```

**Step 2: Build**

Run: `npm run build`
Expected: clean compile; `theme.css` contains `--caret-color` and the `.inline-title` rule.

**Step 3 (Sean, manual): Visual verify**

- Live Preview: caret is amber; the caret's line has a barely-there warm lift;
  select text → amber selection; inline title at top is amber with the same glow
  as the tab above it.
- Reading view: inline title identical; selection identical. (No caret/active
  line — expected.)
- Source mode: caret amber.

**Step 4: Commit**

```bash
git add src/components/_editor.scss theme.css
git commit -m "feat: editor focus chain — glowing title, amber caret, lit line"
```

---

## Task 2: QA + tuning

**Step 1 (Sean, manual):** long-form writing feel check — is the active-line tint
ambient or annoying? Is the caret glow-less amber enough against `#1a1714`?
Tune alphas in `_editor.scss`; delete the active-line rule entirely if it bugs you.

**Step 2: Commit tuning** (skip if none)

```bash
git add src/components/_editor.scss theme.css
git commit -m "style: focus chain tuning pass"
```

## Done criteria

- Build clean; chain reads tab → file → title → caret in one language.
- Glow count unchanged at three (tab, file, title) — nothing else glows.
- Inline title + selection verified in BOTH Live Preview and reading view.
