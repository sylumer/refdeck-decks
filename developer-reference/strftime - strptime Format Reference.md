---
theme: default
version: 1.0
tags: [strftime, dates, reference]
---

# strftime / strptime Format Reference

The `%`-directive table shared (with minor platform quirks) by C's `strftime`/`strptime`, Python's `datetime.strftime`, Ruby's `Time#strftime`, and shell `date`.

## Date directives

| Directive   | Meaning                           | Example    |
| :---------- | :-------------------------------- | :--------- |
| `%Y`        | 4-digit year                      | `2026`     |
| `%y`        | 2-digit year                      | `26`       |
| `%m`        | Month, zero-padded                | `08`       |
| `%B`        | Full month name                   | `August`   |
| `%b` / `%h` | Abbreviated month name            | `Aug`      |
| `%d`        | Day of month, zero-padded         | `06`       |
| `%e`        | Day of month, space-padded        | `" 6"`     |
| `%A`        | Full weekday name                 | `Thursday` |
| `%a`        | Abbreviated weekday name          | `Thu`      |
| `%j`        | Day of year (001–366)             | `218`      |
| `%U`        | Week number, Sunday-first (00–53) | `31`       |
| `%W`        | Week number, Monday-first (00–53) | `31`       |
| `%V`        | ISO 8601 week number (01–53)      | `32`       |
| `%G`        | ISO 8601 week-based year          | `2026`     |
| `%u`        | ISO weekday, Mon=1..Sun=7         | `4`        |
| `%w`        | Weekday, Sun=0..Sat=6             | `4`        |

## Time directives

| Directive | Meaning                            | Example     |
| :-------- | :--------------------------------- | :---------- |
| `%H`      | Hour, 24h, zero-padded             | `14`        |
| `%I`      | Hour, 12h, zero-padded             | `02`        |
| `%M`      | Minute, zero-padded                | `05`        |
| `%S`      | Second, zero-padded                | `09`        |
| `%p`      | AM/PM                              | `PM`        |
| `%f`      | Microseconds (Python-specific)     | `000000`    |
| `%L`      | Milliseconds (Ruby-specific)       | `000`       |
| `%N`      | Nanoseconds (GNU and macOS `date`) | `000000000` |
| `%Z`      | Timezone name                      | `BST`       |
| `%z`      | UTC offset                         | `+0100`     |

## Common composite formats

| Format                 | Output                     | Notes                         |
| :--------------------- | :------------------------- | :---------------------------- |
| `%Y-%m-%d`             | `2026-08-06`               | ISO 8601 date                 |
| `%Y-%m-%dT%H:%M:%S%z`  | `2026-08-06T14:05:09+0100` | ISO 8601 datetime with offset |
| `%a %b %e %H:%M:%S %Y` | `Thu Aug  6 14:05:09 2026` | C `asctime` layout            |
| `%d/%m/%Y`             | `06/08/2026`               | UK-style date                 |
| `%m/%d/%Y`             | `08/06/2026`               | US-style date                 |
| `%I:%M %p`             | `02:05 PM`                 | 12-hour clock                 |

## Locale / literal

| Directive | Meaning                                |
| :-------- | :------------------------------------- |
| `%%`      | Literal `%`                            |
| `%n`      | Newline                                |
| `%t`      | Tab                                    |
| `%c`      | Locale's full date+time representation |
| `%x`      | Locale's date representation           |
| `%X`      | Locale's time representation           |

## Things to watch out for across languages

- Python's `%f` (microseconds) and Ruby's `%L`/`%N` (milli/nanoseconds) aren't part of the C standard — don't expect them from other C-based implementations. The exception is `%N`, which GNU and macOS `date` both support.
- GNU `date` and BSD/macOS `date` disagree on some flags outside this table (e.g. `-d` vs `-j -f` for parsing) — this card only covers the shared `%`-directive formatting language, not each tool's CLI flags.
- `%U`/`%W`/`%V` are three *different* week-numbering schemes — mixing them up is a classic off-by-one-week bug. `%V` (ISO 8601) is almost always the one you actually want.
- 2-digit `%y` is ambiguous past 2068/before 1969 depending on implementation — prefer `%Y`.
