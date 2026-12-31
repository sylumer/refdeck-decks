---
theme: default
version: 1.0
tags: [regex, posix, ere, reference]
---

# Regex: POSIX ERE

POSIX Extended Regular Expressions — `grep -E`, `egrep` (deprecated wrapper for the same thing), `awk`, and `sed -E`/`sed -r`.

## What's simply not there

- **No non-greedy/lazy quantifiers** — `*?`, `+?` etc. don't exist. Everything is greedy, always.
- **No lookaround at all.**
- **No non-capturing groups** — `(...)` always captures; there's no `(?:...)`.
- **No `\d`, `\w`, `\s` shorthand classes** in strict POSIX — use POSIX character classes instead (below). GNU tools (grep, sed, awk) extend ERE to accept `\w` and `\s`, but not `\d`, and none of these is portable POSIX. macOS's BSD `grep -E` does accept `\d`; its `sed` and `awk` do not.
- **No backreferences** in the POSIX standard itself (though some ERE implementations, including GNU's, accept `\1` as an extension — don't rely on it if portability matters).

## POSIX character classes

Used inside `[...]`, and the only portable way to express e.g. "any letter" or "any digit":

| Class                         | Meaning               |
| :---------------------------- | :-------------------- |
| `[[:alpha:]]`                 | Letters               |
| `[[:digit:]]`                 | Digits                |
| `[[:alnum:]]`                 | Letters + digits      |
| `[[:space:]]`                 | Whitespace            |
| `[[:punct:]]`                 | Punctuation           |
| `[[:upper:]]` / `[[:lower:]]` | Case-specific letters |

Note the double brackets — `[[:digit:]]` is a class *inside* a bracket expression, not shorthand on its own.

## What does work

Unescaped (no backslash needed, unlike BRE): `(`, `)`, `{`, `}`, `+`, `?`, `|`.

```sh
grep -E '^(foo|bar)[0-9]{2,4}$' file.txt
sed -E 's/(19|20)[0-9]{2}/YEAR/g' file.txt
```
