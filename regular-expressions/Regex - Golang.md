---
theme: default
version: 1.0
tags: [regex, golang, go, reference]
---

# Regex: Golang

Go's `regexp` package is the one to read most carefully before assuming anything carries over — it deliberately implements a **different, smaller** language (RE2 syntax) for a hard guarantee: 'linear-time matching, no catastrophic backtracking, ever'.

## What's simply not there

- **No backreferences** (`\1`, `\k<name>`) — RE2's linear-time guarantee is incompatible with them.
- **No lookaround at all** — no `(?=...)`, `(?!...)`, `(?<=...)`, `(?<!...)`.
- **No possessive quantifiers, no atomic groups.**

If a pattern you're porting from PCRE2/Java/.NET uses any of the above, it will not compile, or will compile to something that doesn't mean what you think — check `regexp.Compile`'s returned error.

## Pattern syntax

```go
re := regexp.MustCompile(`foo\d+`)
re.FindString(s)
re.FindAllString(s, -1)
re.ReplaceAllString(s, "bar")
```

Prefer raw string literals (`` `...` ``) for patterns so backslashes don't need doubling.

## Flags

Set inline at the start of the pattern, not as a separate parameter:

| Syntax | Meaning                                             |
| :----- | :-------------------------------------------------- |
| `(?i)` | Case-insensitive                                    |
| `(?m)` | Multiline (`^`/`$` match line boundaries)           |
| `(?s)` | Dotall (`.` matches newline)                        |
| `(?U)` | Ungreedy — swaps greedy/lazy meaning of quantifiers |

Flags can be scoped to part of the pattern: `(?i:foo)bar` makes only `foo` case-insensitive.

## Groups

| Syntax          | Meaning             |
| :-------------- | :------------------ |
| `(...)`         | Capturing group     |
| `(?:...)`       | Non-capturing group |
| `(?P<name>...)` | Named group         |

## Unicode

`\d`, `\w`, `\s` are ASCII by default; use `\pN` / `\p{Greek}` / `\p{L}` style Unicode character classes explicitly when needed. Go source files are UTF-8, and `regexp` operates on runes.
