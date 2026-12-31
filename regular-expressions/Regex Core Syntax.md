---
theme: default
version: 1.0
tags: [regex, reference]
plugins: [com.thoughtasylum.callout]
---

# Regex Core Syntax

The character classes, quantifiers, groups, anchors, and lookaround tokens that are shared — usually identically, occasionally with small caveats — across almost every modern regex engine.

{callout type="warning" title="Engines Matter"}
Do ensure you check your specific regular expression engine/syntax for variations and "quirks".
{/callout}

## Character classes

| Token    | Matches                                                          |
| :------- | :--------------------------------------------------------------- |
| `.`      | Any character except newline (unless a "dotall"/`s` flag is set) |
| `\d`     | A digit (`[0-9]`)                                                |
| `\D`     | A non-digit                                                      |
| `\w`     | A word character (`[A-Za-z0-9_]`)                                |
| `\W`     | A non-word character                                             |
| `\s`     | Whitespace (space, tab, newline, ...)                            |
| `\S`     | Non-whitespace                                                   |
| `[abc]`  | Any of `a`, `b`, `c`                                             |
| `[^abc]` | Anything except `a`, `b`, `c`                                    |
| `[a-z]`  | Any char in the range a–z                                        |
| `\b`     | Word boundary (zero-width)                                       |
| `\B`     | Not a word boundary                                              |

Whether `\d`/`\w`/`\s` are ASCII-only or Unicode-aware by default varies by engine.

## Quantifiers

| Token                   | Means                                   |
| :---------------------- | :-------------------------------------- |
| `*`                     | 0 or more                               |
| `+`                     | 1 or more                               |
| `?`                     | 0 or 1                                  |
| `{n}`                   | Exactly n                               |
| `{n,}`                  | n or more                               |
| `{n,m}`                 | Between n and m                         |
| `*?` `+?` `??` `{n,m}?` | Lazy (non-greedy) versions of the above |

Quantifiers are greedy by default — `.*` grabs as much as possible then backtracks; append `?` to make any of them lazy (match as little as possible instead).

Some engines (PCRE2, Java, ICU, Python 3.11+) also support **possessive** quantifiers (`*+`, `++`, `?+`, `{n,m}+`) that grab greedily and never backtrack. .NET has no possessive quantifiers, but its atomic groups `(?>...)` do the same job.

## Groups & alternation

| Token            | Means                                                                                                                                     |
| :--------------- | :---------------------------------------------------------------------------------------------------------------------------------------- |
| `(...)`          | Capturing group                                                                                                                           |
| `(?:...)`        | Non-capturing group                                                                                                                       |
| `(?<name>...)`   | Named capturing group (Python uses `(?P<name>...)`; PCRE2, Go and Rust accept both)                                                       |
| `\|`             | Alternation ("or")                                                                                                                        |
| `\1`, `\k<name>` | Backreference to group 1 / named group, inside the pattern (Python uses `(?P=name)` for named groups; Go and Rust have no backreferences) |
| `$1`, `\1`       | Backreference in the *replacement* string (varies by tool)                                                                                |

## Anchors

| Token | Means                                            |
| :---- | :----------------------------------------------- |
| `^`   | Start of string (or line, in multiline mode)     |
| `$`   | End of string (or line, in multiline mode)       |
| `\A`  | Start of string, always (ignores multiline mode) |
| `\z`  | End of string, always (ignores multiline mode)   |

These two vary. In PCRE2, Java, .NET and ICU, `\Z` also matches just before a final newline. In Python, `\Z` means the very end of the string, and `\z` is only accepted from 3.14. Go and Rust have `\z` but no `\Z`. JavaScript has neither, nor `\A`: use `^` and `$` without the `m` flag.

## Lookaround

| Token      | Means               | Support                                                                                                                                                                                       |
| :--------- | :------------------ | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `(?=...)`  | Positive lookahead  | Widely supported                                                                                                                                                                              |
| `(?!...)`  | Negative lookahead  | Widely supported                                                                                                                                                                              |
| `(?<=...)` | Positive lookbehind | Not in Go or Rust. Fixed width only in Python. Bounded length in ICU and PCRE2 (10.43+). Java also allows `+` and `*`, but not an unbounded repeated group. Any length in .NET and JavaScript |
| `(?<!...)` | Negative lookbehind | Same caveats as above                                                                                                                                                                         |

Example — match `foo` only when *not* followed by `bar`: `foo(?!bar)`.

## Common flags (concept, not syntax)

| Flag               | Meaning                                                                                       |
| :----------------- | :-------------------------------------------------------------------------------------------- |
| Case-insensitive   | Ignore case                                                                                   |
| Multiline          | `^`/`$` match line boundaries, not just string ones                                           |
| Dotall/single line | `.` matches newline too                                                                       |
| Global             | Find all matches, not just the first (some engines: a flag; others: a separate function call) |
| Extended/verbose   | Ignore whitespace + allow comments in the pattern                                             |

Every engine tends to define these differently, so again check your language/engine requirements for details.
