---
theme: default
version: 1.0
tags: [regex, python, reference]
---

# Regex: Python

The specifics in relation to Python's `re` module and `regex`, the popular third-party drop-in that adds what `re` is missing.

## Pattern syntax

```python
import re
re.match(pattern, s)      # anchored at start of string only
re.search(pattern, s)     # anywhere in string
re.fullmatch(pattern, s)  # whole string must match
re.findall(pattern, s)    # all non-overlapping matches
re.sub(pattern, repl, s)
```

`re.match` implicitly anchors at position 0 — a common source of confusion vs. `search`. Use `re.fullmatch` to require the *entire* string to match, not just a prefix.

## Flags

Passed as a constant from the `re` module (or inline `(?x)` in the pattern):

| Flag                     | Meaning                                                         |
| :----------------------- | :-------------------------------------------------------------- |
| `re.IGNORECASE` / `(?i)` | Case-insensitive                                                |
| `re.MULTILINE` / `(?m)`  | `^`/`$` match line boundaries                                   |
| `re.DOTALL` / `(?s)`     | `.` matches newline                                             |
| `re.VERBOSE` / `(?x)`    | Ignore whitespace, allow `#` comments in the pattern            |
| `re.ASCII` / `(?a)`      | Make `\w`, `\d`, `\s`, `\b` ASCII-only instead of Unicode-aware |

`\w`/`\d`/`\s` are Unicode-aware by default on `str` patterns (not `bytes`).

## Groups & backreferences

| Syntax                    | Meaning                                                      |
| :------------------------ | :----------------------------------------------------------- |
| `(?P<name>...)`           | Named group (the `P` is required, unlike most other engines) |
| `\1`, `(?P=name)`         | Backreference in the pattern                                 |
| `\1`, `\g<1>`, `\g<name>` | Backreference in `re.sub` replacement                        |

## Lookaround

Lookahead and lookbehind are both supported, but **lookbehind must be fixed-width** — `(?<=\d{3})` is fine, `(?<=\d+)` raises `error: look-behind requires fixed-width pattern`. This is the single biggest Python-specific gotcha coming from .NET or JavaScript. The third-party `regex` module lifts this restriction.

## Possessive quantifiers / atomic groups

Added in **Python 3.11**: `*+`, `++`, `?+`, `{n,m}+` and `(?>...)` atomic groups. Not available on earlier versions — check the target Python version before relying on them.
