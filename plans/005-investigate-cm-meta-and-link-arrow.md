# Plan 005: Investigate `.cm-meta` over-reach and the ↗ duplication on formatted links

> **Executor instructions**: This is an INVESTIGATE plan, not a fix plan. The
> deliverable is an investigation doc plus (only if the evidence is conclusive)
> a narrowly scoped selector change. Follow the steps; run every verification;
> honor the STOP conditions. When done, update the status row for this plan in
> `plans/README.md` — unless a reviewer dispatched you and told you they
> maintain the index.
>
> **Drift check (run first)**: `git diff --stat 8a88bfa..HEAD -- src/components/_code.scss src/_base.scss`
> (Plans 003/004 may have landed — value→variable churn in these files is fine.
> What must still be true: an unscoped `.cm-meta` color rule in `_code.scss`,
> and the `.cm-link:not(.cm-formatting)::after` rule in `_base.scss`. If either
> rule is gone, that part of the investigation is moot — note it and skip.)

## Status

- **Priority**: P3
- **Effort**: S
- **Risk**: LOW (investigation; the optional fix is a selector-scoping change)
- **Depends on**: plans/002-kitchen-sink-refresh.md (adds the QA case for the arrow)
- **Category**: bug (investigate)
- **Planned at**: commit `8a88bfa`, 2026-06-12

## Why this matters

Two Live Preview rules are broader than their intent, and neither can be confirmed from CSS alone — they depend on which DOM classes Obsidian's CodeMirror actually emits:

1. `src/components/_code.scss:145-146` colors **all** `.cm-meta` comment-gray. The intent is code-block metadata, but CodeMirror's markdown mode uses `cm-meta` on non-code tokens too — known: hashtags (`.cm-hashtag.cm-meta`, currently rescued only because the tag-chip rule at `src/_base.scss:156` has higher specificity); suspected: escape characters, frontmatter fences, possibly HTML tags in markdown. If confirmed, non-code metadata is being silently tinted off-palette.
2. `src/_base.scss:107-116` appends a `↗` per `.cm-link` span. A link label with formatting inside (`[a **bold** word](...)`) likely splits into multiple `.cm-link` spans → multiple arrows.

The repo has a working method for exactly this kind of question: inspect Obsidian's app bundle, as done in `docs/investigations/2026-06-09-title-properties-dom.md`. The output of this plan is a `docs/investigations/` entry (a repo convention — see CLAUDE.md's parent instructions) and, only on conclusive evidence, a tightened selector.

## Current state

- `src/components/_code.scss:145-146` (at `8a88bfa`):

```scss
.cm-comment,
.cm-meta                         { color: #{tokens.$syn-comment}; }
```

- `src/_base.scss:107-116`:

```scss
.markdown-rendered .external-link::after,
.cm-link:not(.cm-formatting)::after {
  content: "↗";
  ...
}
```

- The tag-chip rescue (`src/_base.scss:153-163`): `.cm-hashtag.cm-meta` (specificity 0,2,0) out-specifies the bare `.cm-meta` (0,1,0) — tags survive *by accident of specificity*, which is the smell that motivated this investigation.
- Prior art for the method: `docs/investigations/2026-06-09-title-properties-dom.md` (read it first — it documents how DOM facts were verified against the app bundle) and `docs/investigations/2026-05-22-code-syntax-highlighting-two-engines.md` (explains the two-highlighter architecture: Prism in reading view, CodeMirror in Live Preview).
- Obsidian is installed locally at `/Applications/Obsidian.app`; its JS lives in `app.asar` under `Contents/Resources`. Extraction is read-only with respect to this repo: extract to `/tmp` only.
- Verification constraint (from `CLAUDE.md`): you cannot drive the Obsidian UI. Final visual confirmation belongs to Sean; your job is bundle evidence + QA setup.

## Commands you will need

| Purpose | Command | Expected on success |
|---------|---------|---------------------|
| Extract bundle | `npx -y @electron/asar extract "/Applications/Obsidian.app/Contents/Resources/app.asar" /tmp/obsidian-app` | exit 0, files in /tmp/obsidian-app |
| Search bundle | `grep -o '...' /tmp/obsidian-app/app.js` (it's minified — use `grep -o` with context windows, not line output) | hits to analyze |
| Build (only if applying the fix) | `npm run build` | exit 0 |

Note: Obsidian also ships lazy-loaded chunks; if `app.js` alone is inconclusive, grep the whole extracted dir: `grep -rlo "cm-meta" /tmp/obsidian-app | head`.

## Scope

**In scope**:
- `docs/investigations/2026-XX-XX-cm-meta-and-link-arrow.md` (create; date = run date; follow the structure of the two existing investigation docs)
- `src/components/_code.scss` — ONLY the `.cm-meta` selector line, ONLY if evidence is conclusive
- `src/_base.scss` — ONLY the `.cm-link...::after` selector, ONLY if evidence is conclusive
- `theme.css` (rebuilt, only if a fix is applied)

**Out of scope** (do NOT touch):
- Any other rule in either file; any other file in `src/`.
- The `qa/kitchen-sink.md` QA case — plan 002 owns it.
- Do not "fix" the tag-chip specificity rescue — if `.cm-meta` gets scoped to code blocks, the rescue becomes belt-and-suspenders, which is fine.

## Git workflow

- Branch: `advisor/005-cm-meta-link-arrow`.
- Commit 1: the investigation doc (`docs:` prefix). Commit 2 (only if applying): the fix (`fix:` prefix).
- Do NOT push (no remote) or open a PR.

## Steps

### Step 1: Read the prior investigations

Read `docs/investigations/2026-06-09-title-properties-dom.md` and `docs/investigations/2026-05-22-code-syntax-highlighting-two-engines.md` for method and doc structure.

**Verify**: you can state, from the second doc, why a `.cm-*` change never affects reading view (different engine — Prism).

### Step 2: Enumerate `cm-meta` emitters in the bundle

Extract the bundle (command above). Find where the markdown/HyperMD modes assign the `meta` style. Useful patterns against minified code:

```
grep -o '.\{60\}meta.\{60\}' /tmp/obsidian-app/app.js | grep -i 'hashtag\|escape\|frontmatter\|hmd\|formatting' | head -40
grep -o '"[a-z-]* meta[ "]' /tmp/obsidian-app/app.js | sort | uniq -c | sort -rn | head
```

Record every token type that gets `meta` **outside fenced code blocks** (known candidate: hashtags; check escapes `\*`, frontmatter `---` fences, HTML tags, footnote refs). For each, note whether another Tungsten or Obsidian rule already overrides the color.

**Verify**: the investigation doc lists each emitter with the bundle evidence string that proves it (a short quoted fragment, not a giant dump).

### Step 3: Decide and (maybe) scope the `.cm-meta` rule

Decision rule:
- If `meta` is emitted on **at least one** non-code token type that has no higher-specificity override → scope the rule. Replace `.cm-meta` in `src/components/_code.scss` with `.HyperMD-codeblock .cm-meta` (metadata *inside* code block lines), keeping `.cm-comment` global as-is:

```scss
.cm-comment,
.HyperMD-codeblock .cm-meta      { color: ...same value...; }
```

  Also check the bottom rule (`_code.scss:149-152` makes `.cm-comment` italic) — it does not mention `.cm-meta`; leave it.
- If every `meta` emitter outside code blocks is already overridden, or `meta` provably only fires inside code contexts → no change; record the proof.

**Verify (if changed)**: `npm run build` → exit 0; `grep -n "HyperMD-codeblock .cm-meta" theme.css` → present; bare `.cm-meta` selector gone from the syntax-palette section of `theme.css`.

### Step 4: Confirm the `.cm-link` span-splitting behavior

In the bundle, check how the markdown mode tokenizes a link label containing strong/em — does the label produce one span or several spans each carrying `link`? Search hints:

```
grep -o '.\{80\}link.\{80\}' /tmp/obsidian-app/app.js | grep -i 'strong\|em[^a-z]\|formatting' | head -20
```

Decision rule:
- If multiple `.cm-link` spans per label is confirmed → the `::after` needs to fire only on the **last** link span of the label. CSS cannot express "last span of this token run" reliably; the pragmatic fix is to keep the arrow but suppress duplicates is NOT cleanly possible — so if confirmed, the recommendation (record it, don't implement beyond a proposal) is to scope the arrow to reading view only, or accept the glitch. Write up the options with trade-offs; **do not change `_base.scss` unless the evidence also reveals a clean selector** (e.g. Obsidian emits a distinguishable class on the final span — look for one).
- If labels provably stay in a single span → record that the suspicion is unfounded; no change.

**Verify**: the doc contains the bundle evidence and a clear verdict: `confirmed / refuted / inconclusive`, with the chosen action.

### Step 5: Write the investigation doc and hand off visual QA

Create `docs/investigations/<date>-cm-meta-and-link-arrow.md` matching the existing docs' structure (Context, Key findings, How it works, Gotchas, References). End with a "Visual confirmation for Sean" checklist: open `qa/kitchen-sink.md` in Live Preview and check (a) the formatted-link line added by plan 002 shows exactly one ↗, (b) tags, escapes, and frontmatter delimiters are not comment-gray (or are, if the fix was applied — state the expected after-state precisely).

**Verify**: `ls docs/investigations/ | grep cm-meta` → one file.

## Test plan

- The bundle greps in steps 2 and 4 are the evidence-gathering tests.
- If the `.cm-meta` fix is applied: `npm run build` exits 0 and the only `theme.css` change is the scoped selector (check with `git diff theme.css` — diff confined to the syntax-palette rules).
- Final acceptance is Sean's visual pass against the step-5 checklist.

## Done criteria

ALL must hold:

- [ ] Investigation doc exists in `docs/investigations/` with bundle evidence for both questions and an explicit verdict each
- [ ] If `.cm-meta` was scoped: build passes and `git diff theme.css` is confined to that rule
- [ ] No edits to `_base.scss` unless a clean last-span selector was found and documented
- [ ] `/tmp/obsidian-app` extraction was to /tmp only (`git status` shows nothing unexpected)
- [ ] `plans/README.md` status row updated

## STOP conditions

Stop and report back (do not improvise) if:

- `/Applications/Obsidian.app` doesn't exist or `asar extract` fails — there is no fallback evidence source; the investigation can't proceed honestly.
- The bundle evidence is ambiguous (you can't tell whether a `meta` emitter fires outside code blocks) — record "inconclusive" with what you found; do NOT apply the fix on a hunch.
- Applying the scoped selector changes anything else in `theme.css` beyond the one rule.

## Maintenance notes

- If the `.cm-meta` scoping lands, the tag-chip `opacity: 1`/specificity rescue in `_base.scss` becomes redundant defense — leave it (cheap, and Obsidian's own dimming rule still needs out-specifying).
- Obsidian updates can change CodeMirror token emission — re-run the step-2 grep after major Obsidian upgrades if code-block colors regress.
- Whatever the arrow verdict, the kitchen-sink case from plan 002 keeps the regression visible forever; that's the durable guardrail.
