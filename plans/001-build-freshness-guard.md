# Plan 001: Add an automated guard that `theme.css` never lags `src/`

> **Executor instructions**: Follow this plan step by step. Run every
> verification command and confirm the expected result before moving to the
> next step. If anything in the "STOP conditions" section occurs, stop and
> report — do not improvise. When done, update the status row for this plan
> in `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat 8a88bfa..HEAD -- package.json .githooks README.md CLAUDE.md`
> If any in-scope file changed since this plan was written, compare the
> "Current state" excerpts against the live code before proceeding; on a
> mismatch, treat it as a STOP condition.

## Status

- **Priority**: P1
- **Effort**: S
- **Risk**: LOW
- **Depends on**: none
- **Category**: tests / dx
- **Planned at**: commit `8a88bfa`, 2026-06-12

## Why this matters

This repo is an Obsidian theme whose shipped artifact is the **committed, compiled** `theme.css` — Obsidian loads that file, not the SCSS in `src/`. Today the only thing keeping `theme.css` in sync with `src/` is a sentence in `CLAUDE.md` ("Always `npm run build` before committing"). During development Sean looks at a *separate* dev snippet (`npm run dev` writes to the gitignored test vault), so a stale committed `theme.css` is invisible: everything looks right locally while the shipped artifact silently lags. This plan adds a `check` script and a committed pre-commit hook so a stale `theme.css` fails the commit. The repo has **no git remote**, so CI (GitHub Actions) is not applicable yet — the hook is the right mechanism.

## Current state

- `package.json` — build scripts only, no check script:

```json
"scripts": {
  "build": "sass src/theme.scss theme.css --no-source-map --style=expanded",
  "watch": "sass --watch src/theme.scss theme.css --no-source-map --style=expanded",
  "dev": "sass --watch src/theme.scss:test-vault/.obsidian/snippets/tungsten-dev.css --no-source-map --style=expanded"
},
"devDependencies": { "sass": "^1.77.0" }
```

- No `.githooks/` directory and no `.git/hooks/pre-commit` exist.
- `git remote -v` outputs nothing (no remote → no CI possible).
- `theme.css` is currently fresh: compiling `src/theme.scss` with the locked sass version (1.99.0 per `node_modules`) reproduces it byte-for-byte. Verified 2026-06-12.
- Repo conventions: commits go straight to `main`, conventional-commit-style prefixes (`feat:`, `fix:`, `style:`, `docs:`), e.g. `8a88bfa fix: title-first dedupe — hide leading H1, title sits above properties`.

## Commands you will need

| Purpose | Command | Expected on success |
|---------|---------|---------------------|
| Install | `npm install` | exit 0 |
| Build   | `npm run build` | exit 0, rewrites `theme.css` |
| Check (added by this plan) | `npm run check` | exit 0 when `theme.css` is fresh |

## Scope

**In scope** (the only files you should modify/create):
- `package.json` (add `check` script)
- `.githooks/pre-commit` (create)
- `README.md` (one line in the Develop section)
- `CLAUDE.md` (one line in Build & verify)

**Out of scope** (do NOT touch):
- `theme.css` — never hand-edit; it is compiled output.
- Anything in `src/` — this plan changes no styles.
- No CI workflow files — there is no remote; do not create `.github/`.
- Do not install husky or any new dependency; a plain hook file suffices.

## Git workflow

- Branch: `advisor/001-build-freshness-guard` (repo has no branch convention; work on a branch, let Sean merge).
- One commit, message style matching the repo, e.g. `chore: pre-commit guard — theme.css must match src/`.
- Do NOT push (there is no remote) or open a PR.

## Steps

### Step 1: Add the `check` script

In `package.json`, add to `scripts`:

```json
"check": "sass src/theme.scss /tmp/tungsten-check.css --no-source-map --style=expanded && diff -q /tmp/tungsten-check.css theme.css"
```

This compiles to a temp file (never touching the tree) and diffs against the committed artifact. `diff -q` exits non-zero on mismatch, failing the script.

**Verify**: `npm run check` → exits 0 and prints no diff output (theme.css is currently fresh). Then run `echo "/* x */" >> /tmp/tungsten-check.css; diff -q /tmp/tungsten-check.css theme.css; echo $?` → prints `differ` and `1` (confirms diff signals staleness; this only touched the temp file).

### Step 2: Create the committed hook

Create `.githooks/pre-commit` (executable):

```bash
#!/bin/sh
# Block commits where theme.css doesn't match a fresh compile of src/.
npm run --silent check || {
  echo ""
  echo "✗ theme.css is stale — run 'npm run build' and re-stage it."
  exit 1
}
```

Then activate it and make it executable:

```
chmod +x .githooks/pre-commit
git config core.hooksPath .githooks
```

**Verify**: `git config core.hooksPath` → prints `.githooks`. Then test the hook end-to-end: append a comment line (e.g. `// hook test`) to `src/_tokens.scss`, run `git add -A && git commit -m "hook test"` → the commit must FAIL with the stale message. Revert with `git checkout -- src/_tokens.scss` (and `git reset` if anything was staged).

### Step 3: Document the one-time setup

The hook only fires for clones that have run `git config core.hooksPath .githooks`. Add one line to `README.md` under **Develop** (after the `npm install` bullet):

```markdown
- `git config core.hooksPath .githooks` — one-time: enables the pre-commit guard that blocks commits when `theme.css` is stale
```

And one line to `CLAUDE.md` under **Build & verify** (after the "Always `npm run build` before committing" bullet):

```markdown
- A pre-commit hook (`.githooks/pre-commit`, enabled via `git config core.hooksPath .githooks`) enforces this — `npm run check` compiles to a temp file and diffs against `theme.css`.
```

**Verify**: `grep -n "hooksPath" README.md CLAUDE.md` → one hit in each file.

## Test plan

No test framework exists (CSS theme); the hook test in Step 2 *is* the test:
- Fresh `theme.css` → `npm run check` exits 0, commit proceeds.
- Stale `theme.css` (any `src/` edit without rebuild) → commit blocked with a clear message.

## Done criteria

ALL must hold:

- [ ] `npm run check` exits 0 on a clean tree
- [ ] `.githooks/pre-commit` exists and is executable (`test -x .githooks/pre-commit && echo OK` → `OK`)
- [ ] The Step-2 negative test was performed: a commit with a stale `theme.css` was blocked, then reverted (`git status` clean of test residue)
- [ ] `grep -n "hooksPath" README.md CLAUDE.md` → one hit each
- [ ] `git status` shows no modified files outside the in-scope list
- [ ] `plans/README.md` status row updated

## STOP conditions

Stop and report back (do not improvise) if:

- `npm run check` fails on the **unmodified** tree (theme.css has gone stale since this plan was written — rebuilding it is a separate decision, not yours).
- The repo has acquired a git remote (`git remote -v` non-empty) — CI may then be preferable to a hook; report instead of choosing.
- `sass` is not installed / `npm install` fails.

## Maintenance notes

- If a GitHub remote is added later, mirror this check as a GitHub Actions workflow (`npm ci && npm run check`) and keep the hook for local speed.
- The check is byte-exact, so a sass major upgrade that changes output formatting will trip it — that's correct behavior (rebuild and commit together).
- Reviewer: confirm the hook test in Step 2 was actually run (the negative case is the whole point).
