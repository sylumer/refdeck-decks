---
theme: default
version: 1.0
tags: [markdown, gfm, reference]
---

# Markdown + GFM Syntax Reference

Core Markdown plus the GitHub flavoured Markdown extension.

## Headings

```
# H1
## H2
### H3
```

## Emphasis

| Syntax                    | Renders as        |
| :------------------------ | :---------------- |
| `*italic*` or `_italic_`  | *italic*          |
| `**bold**` or `__bold__`  | **bold**          |
| `***bold italic***`       | ***bold italic*** |
| `~~strikethrough~~` (GFM) | ~~strikethrough~~ |
| `==highlight==` (RefDeck) | ==highlight==     |

## Lists

```
- Unordered item
- Another item
  - Nested item

1. Ordered item
2. Another item
```

- Unordered item
- Another item
  - Nested item

1. Ordered item
2. Another item

## Task lists (GFM)

```
- [x] Done item
- [ ] Not-yet-done item
```

- [x] Done item
- [ ] Not-yet-done item

## Links, images & autolinks

```
[Link text](https://example.com)
![Alt text](image.png)
https://example.com
```

Bare URLs and `www.` addresses (GFM autolink) become clickable without needing `[]()` — try www.example.com — while local images resolve relative to the card file and are inlined automatically.

## Tables (GFM)

```
| Left | Centre | Right |
| :--- | :----: | ----: |
| a    | b      | c     |
```

| Left | Centre | Right |
| :--- | :----: | ----: |
| a    | b      | c     |

## Blockquotes

```
> A quoted line.
> A second line in the same quote.
```

> A quoted line. A second line in the same quote.

## Code

Inline: `` `code` `` renders as `code`.

Fenced, with a language hint for the `highlight` plugin (if enabled) to colourise:

<pre>```swift
let x = 1
```</pre>

## Footnotes

```
Here's a claim that needs a source.[^1]

[^1]: The source.
```

Here's a claim that needs a source.[^1]

[^1]: The source.

## Horizontal rule

```
---
```

## Spacing

- Add two spaces at the end of a line for a new line.
- Add a blank line between two lines for a new paragraph.

## Escaping

Prefix a special character with `\` to render it literally — `\*not italic\*` renders as \*not italic\*.
