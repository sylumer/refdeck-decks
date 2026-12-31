---
theme: default
version: 1.0
tags: [regex, rust, reference]
---

# Regex: Rust

The `regex` crate is, like Go's `regexp`, built on RE2-style syntax for a linear-time guarantee — the same trade-offs apply.

## What's simply not there

- **No backreferences** (`\1`, `\k<name>`) — same linear-time reasoning as RE2/Go.
- **No lookaround at all** — no `(?=...)`, `(?!...)`, `(?<=...)`, `(?<!...)`.
- **No possessive quantifiers, no atomic groups.**

The `fancy-regex` crate is the usual escape hatch when a project genuinely needs backreferences or lookaround and accepts the backtracking-engine trade-off.

## Pattern syntax

```rust
use regex::Regex;
let re = Regex::new(r"foo\d+").unwrap();
re.is_match(text);
re.find(text);
re.replace_all(text, "bar");
```

Raw strings (`r"..."`) avoid doubling backslashes, same idea as Go's backtick literals.

## Flags

Inline at the start of the pattern, same syntax family as Go:

| Syntax | Meaning                                                  |
| :----- | :------------------------------------------------------- |
| `(?i)` | Case-insensitive                                         |
| `(?m)` | Multiline (`^`/`$` match line boundaries)                |
| `(?s)` | Dotall (`.` matches newline)                             |
| `(?x)` | Extended/verbose — ignore whitespace, allow `#` comments |
| `(?U)` | Swap greedy/lazy default for quantifiers                 |

Also settable via `RegexBuilder` methods (`.case_insensitive(true)`, etc.) instead of inline flags.

## Groups & replacement

| Syntax                          | Meaning                                           |
| :------------------------------ | :------------------------------------------------ |
| `(...)`                         | Capturing group                                   |
| `(?:...)`                       | Non-capturing group                               |
| `(?P<name>...)`, `(?<name>...)` | Named group — both forms accepted                 |
| `$1`, `$name`, `${name}`        | Backreference in `replace_all` replacement string |

## Unicode

Unicode support is on by default (`\w`, `\d`, `\s` are Unicode-aware, and `\p{Greek}`/`\p{L}`-style classes work out of the box) — the opposite default from Go, where you opt in.
