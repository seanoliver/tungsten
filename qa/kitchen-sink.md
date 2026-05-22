---
title: Tungsten Kitchen Sink
tags: [theme, qa, sample]
created: 2026-05-21
rating: 5
published: false
---

# Tungsten Kitchen Sink

Body text in **iA Writer Quattro**. The quick brown fox jumps over the lazy dog, then jumps back again to be sure.

Inline styles: **bold**, *italic*, ***bold italic***, ~~strikethrough~~, ==highlight==, `inline code`, H<sub>2</sub>O and E = mc<sup>2</sup>. A #tag and a #nested/tag. An [external link](https://obsidian.md), an [[Internal Note]] wikilink, and an [[Nonexistent Note]] that doesn't resolve. Here is a footnote.[^1]

## Headings

# Heading 1
## Heading 2
### Heading 3
#### Heading 4
##### Heading 5
###### Heading 6

## Lists

Unordered:

- First item
- Second item
  - Nested item
    - Deeper still
- Third item

Ordered:

1. Step one
2. Step two
   1. Sub-step
   2. Another sub-step
3. Step three

Tasks:

Styled states:

- [ ] To-do — empty `[ ]`
- [x] Done — `[x]`
- [/] In-progress — `[/]`
- [-] Cancelled — `[-]`
- [>] Deferred / forwarded — `[>]`
- [!] Important — `[!]`
- [?] Question — `[?]`

Other recognized states (unstyled — default checkbox):

- [<] Scheduling — `[<]`
- [*] Star — `[*]`
- ["] Quote — `["]`
- [l] Location — `[l]`
- [b] Bookmark — `[b]`
- [i] Information — `[i]`
- [S] Amount / savings — `[S]`
- [I] Idea — `[I]`
- [p] Pro — `[p]`
- [c] Con — `[c]`
- [f] Fire — `[f]`
- [k] Key — `[k]`
- [w] Win — `[w]`
- [u] Up — `[u]`
- [d] Down — `[d]`

Formatting + nesting:

- [ ] Task with **bold** and `inline code`
  - [ ] Nested subtask
  - [x] Nested done

## Blockquotes

> A single blockquote, for the warm cozy reading test.
>
> > And a nested blockquote inside it.

## Callouts

> [!note] Note callout
> The default callout type.

> [!tip] Tip
> A helpful tip with a [link](https://obsidian.md).

> [!warning] Warning
> Proceed with caution.

> [!danger] Danger
> This action is destructive.

> [!success] Success
> It worked.

> [!question] Question
> Are you sure about this?

> [!example]- Foldable example (starts collapsed)
> Hidden until you expand it.

> [!quote] Quote
> "The unexamined theme is not worth shipping."
> > [!tip] Nested callout
> > A callout within a callout.

## Code

Inline: `const x = 42;` and a path like `~/.obsidian/themes`.

```ts
// TypeScript
interface Theme {
  name: string;
  dark: boolean;
}
function load(theme: Theme): string {
  const label = `${theme.name} (${theme.dark ? "dark" : "light"})`;
  return label; // comment
}
```

```python
# Python
def greet(name: str) -> str:
    greeting = f"Hello, {name}"
    return greeting  # comment
```

```bash
# Bash
for f in *.scss; do
  sass "$f" "${f%.scss}.css" && echo "built $f"
done
```

```json
{
  "name": "Tungsten",
  "version": "0.0.1",
  "dark": true,
  "tags": ["warm", "mono"]
}
```

```css
.theme-dark {
  --accent: #d99a4e;
  color: var(--accent);
}
```

## Table

| Feature    | Status      | Priority |
|:-----------|:-----------:|---------:|
| Dark mode  | Done        | High     |
| Light mode | Deferred    | Low      |
| Callouts   | In progress | Medium   |

(Columns are left, center, and right aligned.)

## Math

Inline: $e^{i\pi} + 1 = 0$.

Block:

$$
\int_{a}^{b} f(x)\,dx = F(b) - F(a)
$$

## Diagram

```mermaid
graph LR
  A[Write SCSS] --> B[Build]
  B --> C[Reload]
  C --> A
```

## Keyboard keys

Single key: <kbd>A</kbd>. Modifier combo: <kbd>Cmd</kbd> + <kbd>Shift</kbd> + <kbd>P</kbd>. Wider keys: <kbd>Esc</kbd>, <kbd>Tab</kbd>, <kbd>Enter</kbd>, <kbd>Space</kbd>.

## Misc

Press <kbd>Cmd</kbd> + <kbd>E</kbd> to toggle modes.

A horizontal rule follows:

---

An unresolved embed: ![[Internal Note]]

A comment that should not render in reading view: %%this is hidden%%

A line ending in a block reference. ^block-id

[^1]: This is the footnote definition.
