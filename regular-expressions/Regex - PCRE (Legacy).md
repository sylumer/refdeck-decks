---
theme: default
version: 1.0
tags: [regex, pcre, legacy, reference]
---

# Regex: PCRE (Legacy)

The original PCRE library (sometimes called PCRE1), superseded by PCRE2 in 2015 but still what you're targeting if you're on PHP older than 7.3, or any tool that never migrated off `libpcre`.

## What's different from PCRE2

| Feature                           | Legacy PCRE                                                  | PCRE2                                                                        |
| :-------------------------------- | :----------------------------------------------------------- | :--------------------------------------------------------------------------- |
| Lookbehind width                  | **Fixed-width only** — `(?<=\d{3})` fine, `(?<=\d+)` errors  | Bounded variable length from 10.43 (`(?<=\d{1,3})`); `(?<=\d+)` still errors |
| `\K` (reset match start)          | Supported                                                    | Supported                                                                    |
| Recursive patterns `(?R)`, `(?1)` | Supported                                                    | Supported, with refinements                                                  |
| Unicode property support          | Present but less complete                                    | More complete, actively maintained                                           |
| JIT compilation                   | Available (`pcre_study` + `PCRE_STUDY_JIT_COMPILE`)          | Available, on by default in more contexts                                    |
| Maintenance                       | **End of life** — bug fixes continued until 8.45 (June 2021) | Actively maintained                                                          |

If you have any choice in the matter, target PCRE2 — this card exists for compatibility work, not as a recommendation.

## Otherwise, the same as PCRE2

Delimiters, flags (`i`, `m`, `s`, `x`, `u`, `U`), named groups (`(?P<name>...)`, `(?<name>...)`, `(?'name'...)`), possessive quantifiers, atomic groups, and backreference syntax are all shared with PCRE2.
