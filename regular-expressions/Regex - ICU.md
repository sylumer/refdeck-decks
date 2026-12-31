---
theme: default
version: 1.0
tags: [regex, icu, apple, nsregularexpression, reference]
---

# Regex: ICU

ICU (International Components for Unicode) regex is the engine behind Apple's `NSRegularExpression` on macOS, iOS, and the rest of the Apple platforms. It is also used more broadly wherever ICU is embedded (many non-Apple libraries and tools too).

## Pattern syntax (Swift / Foundation)

```swift
let re = try NSRegularExpression(pattern: "foo\\d+", options: [.caseInsensitive])
let matches = re.matches(in: text, range: NSRange(text.startIndex..., in: text))
```

Swift's native `Regex` type (Swift 5.7+, written as a `/.../` literal or built with `Regex("...")`) uses Swift's own engine, not ICU, and does not support everything ICU does (it rejects lookbehind, for one). For ICU behaviour, use `NSRegularExpression`.

## Flags

| `NSRegularExpression.Options` | Inline | Meaning                                                                                                             |
| :---------------------------- | :----- | :------------------------------------------------------------------------------------------------------------------ |
| `.caseInsensitive`            | `(?i)` | Case-insensitive                                                                                                    |
| `.anchorsMatchLines`          | `(?m)` | `^`/`$` match line boundaries                                                                                       |
| `.dotMatchesLineSeparators`   | `(?s)` | `.` matches newline                                                                                                 |
| `.allowCommentsAndWhitespace` | `(?x)` | Ignore whitespace, allow `#` comments                                                                               |
| `.useUnicodeWordBoundaries`   | `(?w)` | `\b` follows Unicode text segmentation (UAX #29), so "can't" is one word. The default `\b` is already Unicode-aware |

## Groups & backreferences

| Syntax           | Meaning                      |
| :--------------- | :--------------------------- |
| `(?<name>...)`   | Named group                  |
| `\1`, `\k<name>` | Backreference in the pattern |
| `(?>...)`        | Atomic group                 |

Possessive quantifiers (`*+`, `++`, `?+`, `{n,m}+`) are supported directly.

## Lookaround

Lookahead is unrestricted. Lookbehind must have a **bounded maximum length** — `(?<=\d{1,3})` compiles, an unbounded `(?<=\d+)` does not. PCRE2 has the same limit, but if you're porting a pattern from .NET or JavaScript that relies on unbounded lookbehind, it needs rewriting for ICU/Apple targets.

## Unicode

ICU is fundamentally a Unicode library, so this is where Unicode property support is deepest: `\p{L}`, `\p{Nd}`, `\p{Script=Greek}`, `\p{Emoji}`, and full script/block/category matching all work without any special mode flag (unlike JavaScript, which needs the `u` or `v` flag, or PCRE2, which needs `u` for non-ASCII text).
