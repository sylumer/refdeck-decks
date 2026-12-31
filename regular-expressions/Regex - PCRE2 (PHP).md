---
theme: default
version: 1.0
tags: [regex, pcre2, php, reference]
---

# Regex: PCRE2 (PHP)

PHP's `preg_*` functions are the most common home for PCRE2 today.

## Pattern syntax

A PCRE2 pattern is wrapped in matching delimiters, not just `/.../`:

```php
preg_match('/foo/i', $subject);
preg_match('#/path/style#i', $subject);   // any non-alphanumeric char works as delimiter
preg_match('~foo~', $subject);
```

Common delimiter choices: `/`, `#`, `~`, `{}`. Pick one that isn't in your pattern to avoid escaping it.

## Flags (after the closing delimiter)

| Flag | Meaning                                                                                      |
| :--- | :------------------------------------------------------------------------------------------- |
| `i`  | Case-insensitive                                                                             |
| `m`  | Multiline (`^`/`$` match line boundaries)                                                    |
| `s`  | Dotall (`.` matches newline)                                                                 |
| `x`  | Extended/verbose (ignore whitespace, allow `#` comments)                                     |
| `u`  | UTF-8 mode — treats subject/pattern as UTF-8; needed for `\p{...}` to work on non-ASCII text |
| `U`  | Ungreedy — swaps greedy/lazy meaning of quantifiers                                          |
| `X`  | No effect since PHP 8.0 (an unknown escape such as `\y` is always an error)                  |

## Groups & backreferences

| Syntax                                          | Meaning                                             |
| :---------------------------------------------- | :-------------------------------------------------- |
| `(?P<name>...)`, `(?<name>...)`, `(?'name'...)` | Named group — all three forms accepted              |
| `\1`, `\k<name>`, `(?P=name)`                   | Backreference in the pattern                        |
| `$1`, `\1`, `${1}`                              | Backreference in `preg_replace` replacement string  |
| `(?>...)`                                       | Atomic group — no backtracking into it once matched |

## Possessive quantifiers

PCRE2 supports possessive quantifiers directly: `*+`, `++`, `?+`, `{n,m}+` — match greedily and never give characters back during backtracking. Useful for both correctness and preventing catastrophic backtracking.

## Lookaround

Both lookahead and lookbehind are supported. Unlike the original PCRE, PCRE2 10.43 and later allows **variable-length lookbehind** as long as it has a maximum length: `(?<=\d{1,3})` is fine (up to 255 characters by default). Unbounded lookbehind such as `(?<=\d+)` is an error. Before 10.43, each alternative had to be a fixed width.

## Notable extras

- `\K` — resets the reported start of the match to this point (keeps everything matched so far out of the result, without needing a lookbehind).
- `(?R)`, `(?1)` — recursive patterns, can match balanced constructs like nested parentheses.
- Unicode properties: `\p{L}`, `\p{Nd}`, `\p{Greek}`, etc. — add the `u` flag so they work on non-ASCII text.
