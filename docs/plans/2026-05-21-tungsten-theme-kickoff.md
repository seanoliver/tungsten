# Tungsten Theme Kickoff — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use executing-plans to implement this plan task-by-task.

**Goal:** Stand up the "Tungsten" Obsidian theme — a warm, monospace-first, dark theme — with a working SCSS build pipeline, a disposable test vault, and the two priority surfaces (code + tasks) styled.

**Architecture:** Token-based SCSS. `src/_tokens.scss` holds the warm palette as SCSS variables (single source of truth). `src/_dark.scss` maps those tokens onto Obsidian's CSS custom properties under `.theme-dark`. Component partials consume the resulting `var(--...)` properties. Everything compiles to a single committed `theme.css` that Obsidian loads.

**Tech Stack:** Dart Sass (`sass` npm package), Obsidian theme conventions (`manifest.json` + `theme.css`, `.theme-dark` class, CSS variables), a gitignored Obsidian test vault symlinked to the repo.

> **Verification model (read first):** CSS themes have no unit tests. For every task, "verify" means: (a) `npm run build` compiles with no error, and (b) Sean visually confirms the change in the kitchen-sink note in Obsidian. Cortex cannot drive the Obsidian UI — Sean is the visual checker. Each task ends with a commit.

> **Reference:** Design doc at `docs/plans/2026-05-21-tungsten-obsidian-theme-design.md`.

---

## Task 0: Initialize git and commit existing docs

**Files:**
- Create: `.gitignore`

**Step 1: Initialize the repo**

```bash
git init
```

**Step 2: Create `.gitignore`**

```gitignore
# Dependencies
node_modules/

# Disposable Obsidian test vault (not part of the published theme)
test-vault/

# OS / editor
.DS_Store

# Build artifacts we don't want — NOTE: theme.css IS committed (Obsidian loads it)
*.css.map
```

**Step 3: Commit the design doc + plan + gitignore**

```bash
git add .gitignore docs/
git commit -m "docs: add Tungsten theme design and kickoff plan"
```

Expected: clean commit; `git status` shows nothing untracked except (none).

---

## Task 1: Scaffold manifest, package.json, and SCSS skeleton

**Files:**
- Create: `manifest.json`
- Create: `package.json`
- Create: `src/theme.scss`
- Create: `src/_tokens.scss`, `src/_dark.scss`, `src/_light.scss`, `src/_base.scss`
- Create: `src/components/_code.scss`, `_checklists.scss`, `_callouts.scss`, `_tables.scss`, `_headings.scss`, `_editor.scss`, `_sidebar.scss`, `_ui.scss`

**Step 1: Write `manifest.json`** (Obsidian's required theme manifest)

```json
{
  "name": "Tungsten",
  "version": "0.0.1",
  "minAppVersion": "1.5.0",
  "author": "Sean Oliver",
  "authorUrl": ""
}
```

**Step 2: Write `package.json`**

```json
{
  "name": "tungsten-obsidian-theme",
  "version": "0.0.1",
  "private": true,
  "description": "Tungsten — a warm, monospace-first Obsidian theme.",
  "scripts": {
    "build": "sass src/theme.scss theme.css --no-source-map --style=expanded",
    "watch": "sass --watch src/theme.scss theme.css --no-source-map --style=expanded"
  },
  "devDependencies": {
    "sass": "^1.77.0"
  }
}
```

**Step 3: Create the entry point `src/theme.scss`**

```scss
// Tungsten — entry point. Compiles to ../theme.css
@use 'tokens';
@use 'dark';
@use 'light';
@use 'base';
@use 'components/headings';
@use 'components/code';
@use 'components/checklists';
@use 'components/callouts';
@use 'components/tables';
@use 'components/editor';
@use 'components/sidebar';
@use 'components/ui';
```

**Step 4: Create all referenced partials as empty stubs**

Each file starts with just a comment header, e.g. `src/components/_code.scss`:

```scss
// Code blocks + inline code + syntax colors
```

(Empty `_tokens.scss` will cause `@use 'tokens'` in `_dark.scss` to work later; for now stubs are fine since nothing references the namespace yet.)

**Step 5: Install deps and build**

```bash
npm install
npm run build
```

Expected: `sass` installs; `theme.css` is created at repo root (will be near-empty). No errors.

**Step 6: Commit**

```bash
git add manifest.json package.json package-lock.json src/ theme.css
git commit -m "feat: scaffold Tungsten theme build pipeline"
```

---

## Task 2: Create disposable test vault + version-controlled kitchen-sink note

**Files:**
- Create: `qa/kitchen-sink.md` (tracked — the canonical QA note)
- Create: `test-vault/` (gitignored) with the theme symlinked in

**Step 1: Write `qa/kitchen-sink.md`** — a note exercising every surface

```markdown
# Tungsten Kitchen Sink

Body text in the prose mono. The quick brown fox jumps over the lazy dog.
*Italic emphasis* and **bold weight** and `inline code`.

## Heading 2
### Heading 3

> A blockquote, for the warm cozy reading test.

- [ ] Unchecked task
- [x] Checked task
- A plain list item
  - Nested item

| Col A | Col B | Col C |
|-------|-------|-------|
| one   | two   | three |

\`\`\`ts
// Code block — the priority surface
function greet(name: string): string {
  const greeting = `Hello, ${name}`;
  return greeting; // comment
}
\`\`\`

> [!note] Callout
> Callout body text.

[An internal link](#) and [[a wikilink]].
```

**Step 2: Create the test vault and symlink the theme**

```bash
mkdir -p test-vault/.obsidian/themes
ln -s "$(pwd)" "test-vault/.obsidian/themes/Tungsten"
cp qa/kitchen-sink.md test-vault/kitchen-sink.md
```

(Symlinking the whole repo into `themes/Tungsten` works because `manifest.json` + `theme.css` sit at repo root, which is what Obsidian requires.)

**Step 3 (Sean, manual): Open the vault and enable the theme**

1. In Obsidian: Open another vault → `test-vault/`.
2. Settings → Appearance → Themes → select **Tungsten**.
3. (Optional) install the community "Hot Reload" plugin for auto-reload on save.

Expected: theme loads without error (it's near-empty, so it'll look like default — that's correct at this stage).

**Step 4: Commit the tracked QA note**

```bash
git add qa/kitchen-sink.md
git commit -m "test: add kitchen-sink QA note and test vault setup"
```

(`test-vault/` is gitignored, so only `qa/kitchen-sink.md` is committed.)

---

## Task 3: Define the warm palette in `_tokens.scss`

**Files:**
- Modify: `src/_tokens.scss`

**Step 1: Write the tokens** (SCSS variables — tune hexes live later)

```scss
// Tungsten tokens — single source of truth. Values are starting points; tune in Obsidian.

// Warm dark surfaces
$bg-base:      #1a1714;
$bg-surface-1: #221e1a;
$bg-surface-2: #2a251f;

// Warm text
$text-normal:  #e8e0d4;
$text-muted:   #b3a995;
$text-faint:   #7d7565;

// Accents
$accent:       #d99a4e; // signature amber/ochre
$accent-2:     #c97b56; // clay-red

// Code syntax (warm, low-saturation)
$syn-keyword:  #c97b56; // clay
$syn-string:   #9aa56b; // olive/sage
$syn-function: #d9a441; // gold
$syn-constant: #b58cc0; // mauve
$syn-comment:  #7d7565; // muted warm

// Type
$font-prose: '"Operator Mono", "MonoLisa", "Cascadia Code", ui-monospace, monospace';
$font-code:  '"Berkeley Mono", "MonoLisa", "JetBrains Mono", ui-monospace, monospace';
```

**Step 2: Build to verify it compiles**

```bash
npm run build
```

Expected: no error. (Output unchanged — tokens aren't consumed yet.)

**Step 3: Commit**

```bash
git add src/_tokens.scss && git commit -m "feat: add warm palette tokens"
```

---

## Task 4: Wire dark mode in `_dark.scss`

**Files:**
- Modify: `src/_dark.scss`

> **Domain knowledge:** Obsidian themes set CSS custom properties under the `.theme-dark` class. Key variables: `--background-primary`, `--background-primary-alt`, `--background-secondary`, `--background-secondary-alt`, `--text-normal`, `--text-muted`, `--text-faint`, `--text-accent`, `--interactive-accent`, `--font-text`, `--font-interface`, `--font-monospace`. Setting these cascades through most of the UI.

**Step 1: Map tokens onto Obsidian variables**

```scss
@use 'tokens';

.theme-dark {
  --background-primary:        #{tokens.$bg-base};
  --background-primary-alt:    #{tokens.$bg-surface-1};
  --background-secondary:      #{tokens.$bg-surface-1};
  --background-secondary-alt:  #{tokens.$bg-surface-2};

  --text-normal: #{tokens.$text-normal};
  --text-muted:  #{tokens.$text-muted};
  --text-faint:  #{tokens.$text-faint};

  --text-accent:        #{tokens.$accent};
  --interactive-accent: #{tokens.$accent};

  // Monospace-first: prose + UI use the prose stack, code uses the code stack.
  --font-text:       #{tokens.$font-prose};
  --font-interface:  #{tokens.$font-prose};
  --font-monospace:  #{tokens.$font-code};
}
```

**Step 2: Build**

```bash
npm run build
```

Expected: compiles; `theme.css` now contains the `.theme-dark` block.

**Step 3 (Sean, manual): Visual verify**

Reload Obsidian. Expected: warm near-black background, warm parchment text, **mono everywhere** (sidebars + editor), amber accent on links/active items.

**Step 4: Commit**

```bash
git add src/_dark.scss theme.css && git commit -m "feat: wire dark mode variables"
```

---

## Task 5: Base typography in `_base.scss`

**Files:**
- Modify: `src/_base.scss`

**Step 1: Set reading comfort + mono-first hierarchy primitives**

```scss
// Comfortable reading defaults + terminal-flavored hierarchy.
body {
  --font-text-size: 16px;
  --line-height-normal: 1.6;
  --file-line-width: 42rem; // sane measure for mono
}

// Headings: hierarchy from size/weight/spacing, not typeface.
.markdown-rendered h1,
.markdown-rendered h2,
.markdown-rendered h3 {
  letter-spacing: 0.02em;
}

// Terminal-style rule under H1/H2 (tune in QA).
.markdown-rendered h2 {
  border-bottom: 1px solid var(--background-modifier-border);
  padding-bottom: 0.2em;
}
```

**Step 2: Build + Step 3 visual verify** (headings feel structured; line length comfortable).

**Step 4: Commit**

```bash
git add src/_base.scss theme.css && git commit -m "feat: base typography and heading hierarchy"
```

---

## Task 6: Code surface in `components/_code.scss` (priority)

**Files:**
- Modify: `src/components/_code.scss`

> **Domain knowledge:** Reading-view syntax highlighting targets `.token.keyword`, `.token.string`, `.token.function`, `.token.comment`, etc. (Prism). Live-preview/editor highlighting targets CodeMirror `.cm-keyword`, `.cm-string`, `.cm-comment`, etc. Map both to the same token colors.

**Step 1: Style code blocks + inline code + syntax**

```scss
@use '../tokens';

.markdown-rendered code,
.cm-inline-code {
  background: var(--background-secondary);
  border-radius: 4px;
}

// Syntax — reading view (Prism)
.token.keyword  { color: #{tokens.$syn-keyword}; }
.token.string   { color: #{tokens.$syn-string}; }
.token.function { color: #{tokens.$syn-function}; }
.token.constant,
.token.number   { color: #{tokens.$syn-constant}; }
.token.comment  { color: #{tokens.$syn-comment}; font-style: italic; }

// Syntax — editor (CodeMirror)
.cm-keyword  { color: #{tokens.$syn-keyword}; }
.cm-string   { color: #{tokens.$syn-string}; }
.cm-comment  { color: #{tokens.$syn-comment}; font-style: italic; }
```

**Step 2: Build + Step 3 visual verify** (code block in kitchen-sink shows warm syntax colors in both editor and reading view).

**Step 4: Commit**

```bash
git add src/components/_code.scss theme.css && git commit -m "feat: warm code block and syntax styling"
```

---

## Task 7: Tasks/daily surface in `components/_checklists.scss` (priority)

**Files:**
- Modify: `src/components/_checklists.scss`

**Step 1: Style checkboxes with a terminal feel**

```scss
@use '../tokens';

// Square, mono-flavored checkboxes with amber check state.
input[type="checkbox"] {
  appearance: none;
  width: 1em; height: 1em;
  border: 1px solid var(--text-faint);
  border-radius: 3px;
  background: transparent;
}
input[type="checkbox"]:checked {
  background: #{tokens.$accent};
  border-color: #{tokens.$accent};
}

// Completed task text: muted, not strikethrough-heavy.
.markdown-rendered li.task-list-item.is-checked {
  color: var(--text-faint);
  text-decoration: none;
}
```

**Step 2: Build + Step 3 visual verify** (task list shows square checkboxes; checked tasks muted with amber boxes).

**Step 4: Commit**

```bash
git add src/components/_checklists.scss theme.css && git commit -m "feat: terminal-style checkboxes and task styling"
```

---

## Done criteria (kickoff)

- `npm run build` compiles cleanly; `theme.css` committed.
- Theme loads in the test vault.
- Kitchen-sink note shows: warm dark bg, mono prose + UI, structured headings, warm code syntax, terminal-style tasks.
- All work committed in small, scoped commits.

## Next (deferred, separate plans)

Light mode (`_light.scss`) · Style Settings toggles · callouts/tables/sidebar/ui polish · graph view, properties, Dataview/Bases · publishing prep (screenshots, manifest finalization, community submission).
