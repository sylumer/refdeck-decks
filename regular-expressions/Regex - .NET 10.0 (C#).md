---
theme: default
version: 1.0
tags: [regex, dotnet, csharp, reference]
---

# Regex: .NET 10.0 (C#)

## Pattern syntax

```csharp
var re = new Regex(@"foo\d+", RegexOptions.IgnoreCase);
re.IsMatch(input);
re.Match(input);
Regex.Replace(input, @"foo", "bar");
```

Use `@"..."` verbatim strings so backslashes don't need doubling. .NET also offers source-generated regex (`[GeneratedRegex(...)]`, .NET 7+) for compile-time-checked, faster patterns, and `RegexOptions.NonBacktracking` (.NET 7+) for a linear-time RE2-like matching mode when catastrophic backtracking is a concern.

## Flags (`RegexOptions`, or inline)

| `RegexOptions`            | Inline | Meaning                                                                            |
| :------------------------ | :----- | :--------------------------------------------------------------------------------- |
| `IgnoreCase`              | `(?i)` | Case-insensitive                                                                   |
| `Multiline`               | `(?m)` | `^`/`$` match line boundaries                                                      |
| `Singleline`              | `(?s)` | `.` matches newline (note: opposite naming convention from most engines)           |
| `IgnorePatternWhitespace` | `(?x)` | Ignore whitespace, allow `#` comments                                              |
| `ExplicitCapture`         | `(?n)` | Only named/explicitly-marked groups capture — unnamed `(...)` become non-capturing |
| `RightToLeft`             | —      | Searches the input from right to left                                              |

## Groups & backreferences

| Syntax                         | Meaning                                                                                                        |
| :----------------------------- | :------------------------------------------------------------------------------------------------------------- |
| `(?<name>...)`, `(?'name'...)` | Named group — both forms accepted                                                                              |
| `\1`, `\k<name>`               | Backreference in the pattern                                                                                   |
| `$1`, `${name}`                | Backreference in `Regex.Replace` replacement string (**not** `\1`)                                             |
| `(?<name1-name2>...)`          | Balancing group — .NET-only, tracks nested/balanced constructs by popping `name2`'s capture stack into `name1` |

## Lookaround

Both lookahead and lookbehind support **fully variable-length** content — `(?<=\d+)` and even `(?<=(ab)+)` work, unlike ICU and PCRE2 (bounded length only) or Python's `re` (fixed width only). This is because .NET's engine can genuinely scan backward rather than simulating it forward.
