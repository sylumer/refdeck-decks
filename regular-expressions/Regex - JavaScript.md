---
theme: default
version: 1.0
tags: [regex, javascript, reference]
---

# Regex: JavaScript

## Pattern syntax

```js
/foo/i.test(str);
new RegExp('foo', 'i');
str.match(/foo/g);
str.matchAll(/foo/g);   // requires the g flag, or throws
str.replace(/foo/g, 'bar');
```

A plain `/pattern/` literal without `g` only ever gives the **first** match from `match`/`replace` — add `g` for all-matches behaviour.

## Flags

| Flag | Meaning                                                                                     |
| :--- | :------------------------------------------------------------------------------------------ |
| `g`  | Global — find all matches, not just the first                                               |
| `i`  | Case-insensitive                                                                            |
| `m`  | Multiline (`^`/`$` match line boundaries)                                                   |
| `s`  | Dotall (`.` matches newline) — specified in ES2018                                          |
| `u`  | Unicode mode — treats pattern/string as Unicode code points, enables `\p{...}`              |
| `y`  | Sticky — matches only starting at `lastIndex`, doesn't scan ahead                           |
| `d`  | Generate match indices (`.indices` on the result) — specified in ES2022                     |
| `v`  | Upgraded Unicode mode (set notation in classes, `\p{...}` in classes) — specified in ES2024 |

## Groups & backreferences

| Syntax                                | Meaning                                                      |
| :------------------------------------ | :----------------------------------------------------------- |
| `(?<name>...)`                        | Named group — specified in ES2018                            |
| `\1`, `\k<name>`                      | Backreference in the pattern                                 |
| `$1`, `$<name>`, `$&`, `` $` ``, `$'` | Backreference/whole-match/before/after in `replace()` string |

No possessive quantifiers, no atomic groups — JS has neither.

## Lookaround

Lookahead has always been supported. Lookbehind (`(?<=...)`, `(?<!...)`) landed in ES2018 — not available in older engines (notably Safari before 16.4, released in March 2023). Both support variable-length content.

## Unicode gotcha

Without the `u` flag, JavaScript iterates a string by UTF-16 code unit, so `.` and character classes can split a surrogate pair (astral characters like emoji) in half. Add `u` (or `v`) whenever the subject might contain non-BMP characters.
