---
theme: default
version: 1.0
tags: [regex, posix, bre, grep, sed, reference]
---

# Regex: POSIX BRE (grep/sed)

POSIX Basic Regular Expressions — the *default* mode of `grep` and `sed` with no flag given.

This is the flavour that trips people up most, because most of the "normal" regex metacharacters are just literal characters unless you escape them — backwards from pretty much every other regular expression engine.

## The escaping is inverted

| Want             | BRE syntax                                                  | Bare character means                      |
| :--------------- | :---------------------------------------------------------- | :---------------------------------------- |
| Capturing group  | `\(...\)`                                                   | `(` and `)` alone are literal parentheses |
| Alternation      | GNU extension only: `\|` (not POSIX-standard at all in BRE) | `\|` alone is a literal pipe              |
| `{n,m}` interval | `\{n,m\}`                                                   | `{` and `}` alone are literal braces      |
| One-or-more      | `\+` (GNU extension; not POSIX-standard BRE)                | `+` alone is a literal plus               |
| Zero-or-one      | `\?` (GNU extension; not POSIX-standard BRE)                | `?` alone is a literal question mark      |

Only `*`, `^` (at the start), `$` (at the end), `.`, and `[...]` are special *without* escaping — everything else needs a backslash to become a metacharacter, or is simply unavailable in strict POSIX BRE.

## What is native to BRE (no escaping needed)

- `.` — any character
- `*` — zero or more of the preceding atom
- `^` / `$` — anchors, but *only* special at the very start/end of the pattern; a bare `^` in the middle is literal
- `[abc]`, `[^abc]`, `[a-z]`, `[[:alpha:]]` etc. — bracket expressions, same as ERE

## Backreferences — the one place BRE is *more* capable

`\1` through `\9` referring back to `\(...\)` groups are standard, portable BRE — unlike ERE, where backreferences are a non-portable extension. `grep '\(.\)\1'` finds any doubled character.

## Practical examples

```
grep '^\(foo\|bar\)$' file.txt      # GNU grep: alternation via \|
sed 's/\([0-9]\{4\}\)-\([0-9]\{2\}\)/\2\/\1/' file.txt   # swap YYYY-MM to MM/YYYY
```

Add `-E` (`grep -E`, `sed -E`/`-r`) to switch to POSIX Extended instead and get the unescaped metacharacters back.
