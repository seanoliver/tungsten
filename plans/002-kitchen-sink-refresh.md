# Plan 002: Make the kitchen-sink QA note true again and cover the newest features

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat 8a88bfa..HEAD -- qa/kitchen-sink.md src/components/_checklists.scss`
> If any in-scope file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P2
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none
- **Category**: docs
- **Planned at**: commit `8a88bfa`, 2026-06-12

## Why this matters

This theme has **no automated visual tests** — `qa/kitchen-sink.md` is the entire QA harness: Sean opens it in Obsidian after each change and eyeballs every surface. That only works if the note (a) describes the theme truthfully and (b) actually exercises the features. Today it fails both: it claims fifteen task states are "unstyled — default checkbox" when `src/components/_checklists.scss:101-133` styles every one of them with a colored box + Lucide icon, and it has no case for two newer features (the title-first H1 dedupe, and external links whose label contains formatting — the case that would expose the suspected duplicate-↗ bug that plan 005 investigates).

## Current state

- `qa/kitchen-sink.md` — the QA note, committed. Line 54 reads:

```markdown
Other recognized states (unstyled — default checkbox):
```

  …followed by 15 states (`[<]`, `[*]`, `["]`, `[l]`, `[b]`, `[i]`, `[S]`, `[I]`, `[p]`, `[c]`, `[f]`, `[k]`, `[w]`, `[u]`, `[d]`).

- `src/components/_checklists.scss:101-133` — a `$secondary` map styles **all fifteen** of those states: each gets its own muted box color and a Lucide icon glyph. The "unstyled" claim is stale.

- `src/components/_editor.scss:23-44` — "title dedupe (title-first)": any **leading H1** in a note body is hidden in both Live Preview and reading view, because the inline title (filename) is treated as THE title. This means the kitchen-sink's own line 9 (`# Tungsten Kitchen Sink`) is intentionally invisible — a tester who doesn't know that will report it as a bug.

- `src/_base.scss:107-116` — Live Preview appends a `↗` glyph via `.cm-link:not(.cm-formatting)::after`. This is per-*span*; a link label containing bold/italic may split into multiple `.cm-link` spans and render multiple arrows. No kitchen-sink line currently exercises this.

- There is a second copy at `test-vault/kitchen-sink.md`, but `test-vault/` is **gitignored** and may not exist in your checkout. The tracked file `qa/kitchen-sink.md` is canonical; Sean copies it into his vault himself.

## Commands you will need

| Purpose | Command | Expected on success |
|---------|---------|---------------------|
| Confirm scope untouched | `git status --short` | only `qa/kitchen-sink.md` modified |

(No build needed — this plan touches no SCSS.)

## Scope

**In scope** (the only file you should modify):
- `qa/kitchen-sink.md`

**Out of scope** (do NOT touch):
- Any file in `src/` — if the QA note reveals a styling bug, that's plan 005's territory; do not fix styles here.
- `test-vault/**` — gitignored local vault; Sean syncs it himself.
- `theme.css` — compiled output.

## Git workflow

- Branch: `advisor/002-kitchen-sink-refresh`.
- One commit, message style matching the repo (`docs:` prefix), e.g. `docs: kitchen-sink — styled secondary states, dedupe note, formatted-link case`.
- Do NOT push (no remote exists) or open a PR.

## Steps

### Step 1: Fix the stale "unstyled" claim

In `qa/kitchen-sink.md`, change line 54 from:

```markdown
Other recognized states (unstyled — default checkbox):
```

to:

```markdown
Other recognized states (each styled: muted color box + Lucide icon):
```

**Verify**: `grep -n "unstyled" qa/kitchen-sink.md` → no matches.

### Step 2: Document the intentionally-hidden leading H1

Immediately after line 9 (`# Tungsten Kitchen Sink`), insert a blank line and this paragraph:

```markdown
*(Expected: the H1 above is intentionally hidden by Tungsten's title-first dedupe — you should see exactly one title at the top of this note, the inline title, sitting above the properties block. If you see two titles, or no title, that's a regression.)*
```

**Verify**: `grep -n "title-first dedupe" qa/kitchen-sink.md` → one match, on the line after the H1.

### Step 3: Add the formatted-link case

In the inline-styles paragraph (currently line 13, beginning "Inline styles:"), append two sentences to the end of the paragraph:

```markdown
A link with formatting inside its label: [a **bold** word in a link](https://obsidian.md). *(Expected in Live Preview: exactly ONE ↗ arrow after the label — multiple arrows are a known suspect, see plans/005.)*
```

**Verify**: `grep -n "bold\*\* word in a link" qa/kitchen-sink.md` → one match.

### Step 4: Confirm nothing else changed

**Verify**: `git diff --stat` → exactly one file changed (`qa/kitchen-sink.md`), roughly +4/-1 lines.

## Test plan

The QA note *is* the test infrastructure. Final acceptance is visual and belongs to Sean (the executor cannot drive Obsidian — this is a documented constraint in `CLAUDE.md`). Note for Sean's pass, in **Live Preview first**, then reading view:
1. The secondary task states section shows fifteen colored icon boxes, not bare checkboxes.
2. Exactly one title at the top (inline title; the body H1 hidden).
3. The new formatted external link shows one ↗ (if it shows several, that confirms the plan-005 suspicion — report, don't fix).

## Done criteria

ALL must hold:

- [ ] `grep -n "unstyled" qa/kitchen-sink.md` → no matches
- [ ] `grep -n "title-first dedupe" qa/kitchen-sink.md` → one match
- [ ] `grep -cn "↗" qa/kitchen-sink.md` → at least 1
- [ ] `git status --short` shows only `qa/kitchen-sink.md` modified
- [ ] `plans/README.md` status row updated

## STOP conditions

Stop and report back (do not improvise) if:

- Line 54 of `qa/kitchen-sink.md` no longer matches the excerpt above (file drifted).
- You're tempted to edit any SCSS because the QA note "should" render differently — out of scope; record the observation and stop.

## Maintenance notes

- Every new visual feature should land with a kitchen-sink case in the same commit — the note going stale is exactly how finding #4 happened.
- Sean: after merging, copy `qa/kitchen-sink.md` over `test-vault/kitchen-sink.md` so the in-vault copy matches.
- Plan 005 depends on the Step-3 case existing for its visual confirmation.
