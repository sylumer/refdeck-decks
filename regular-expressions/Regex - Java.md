---
theme: default
version: 1.0
tags: [regex, java, reference]
---

# Regex: Java

This card covers what is specific to Java regular expression handling - `java.util.regex` (`Pattern`/`Matcher`).

## Pattern syntax

```java
Pattern p = Pattern.compile("foo", Pattern.CASE_INSENSITIVE);
Matcher m = p.matcher(input);
if (m.find()) { ... }
String out = input.replaceAll("foo", "bar");
```

Flags can be passed as a bitmask to `Pattern.compile`, or set inline in the pattern with `(?i)` etc.

## Flags

| `Pattern` constant        | Inline | Meaning                                                                                         |
| :------------------------ | :----- | :---------------------------------------------------------------------------------------------- |
| `CASE_INSENSITIVE`        | `(?i)` | Case-insensitive (ASCII only unless `UNICODE_CASE` too)                                         |
| `MULTILINE`               | `(?m)` | `^`/`$` match line boundaries                                                                   |
| `DOTALL`                  | `(?s)` | `.` matches newline                                                                             |
| `COMMENTS`                | `(?x)` | Ignore whitespace, allow `#` comments                                                           |
| `UNICODE_CASE`            | `(?u)` | Unicode-aware case folding                                                                      |
| `UNICODE_CHARACTER_CLASS` | `(?U)` | Makes `\w`, `\d`, `\s`, `\b` Unicode-aware (POSIX/Unicode TR18 semantics) instead of ASCII-only |

`\w`/`\d`/`\s` are **ASCII-only by default** — a common surprise coming from Python/PCRE2.

## Groups & backreferences

| Syntax           | Meaning                                                         |
| :--------------- | :-------------------------------------------------------------- |
| `(?<name>...)`   | Named group                                                     |
| `\1`, `\k<name>` | Backreference in the pattern                                    |
| `$1`, `${name}`  | Backreference in `replaceAll`/`replaceFirst` replacement string |
| `(?>...)`        | Atomic group                                                    |

Possessive quantifiers (`*+`, `++`, `?+`, `{n,m}+`) are supported directly, alongside the usual greedy/lazy forms.

## Lookaround

Lookahead is unrestricted. Lookbehind can vary in length: `(?<=\d{1,3})` is fine, and Java 21 also accepts `(?<=\d+)`. An unbounded repeated group such as `(?<=(ab)+)` throws `PatternSyntaxException: Look-behind group does not have an obvious maximum length`. This is looser than Python (fixed width only), PCRE2 and ICU (bounded length only), but stricter than .NET (any length).
