---
theme: default
version: 1.0
tags: [morse, reference, radio]
plugins: [com.thoughtasylum.morse]
---

# Morse Code — Numbers

The digits 0–9. Note the tidy pattern: as the digit climbs from 1 to 5 you add dots and drop dashes off a 5-symbol run, then from 6 to 0 the same thing happens in reverse with dashes.

You can click/tap on an entry to play it.

| Digit | Code    | Play             |
| :---: | :-----: | :--------------- |
| 0     | `-----` | {morse}0{/morse} |
| 1     | `.----` | {morse}1{/morse} |
| 2     | `..---` | {morse}2{/morse} |
| 3     | `...--` | {morse}3{/morse} |
| 4     | `....-` | {morse}4{/morse} |
| 5     | `.....` | {morse}5{/morse} |
| 6     | `-....` | {morse}6{/morse} |
| 7     | `--...` | {morse}7{/morse} |
| 8     | `---..` | {morse}8{/morse} |
| 9     | `----.` | {morse}9{/morse} |

## The pattern, spelled out

- **1–5**: count the dots (1 has one dot then four dashes, ... 5 is all five dots).
- **6–0**: mirror image — count the dashes instead (6 is one dash then four dots, ... 0 is all five dashes).
- Every digit is exactly 5 symbols long, unlike letters which vary from 1 to 4 — useful for telling at a glance (by ear or by eye) that you're mid-number rather than mid-letter.

## Multi-digit example

A callsign suffix or a frequency, run together as one phrase:

{morse}73{/morse}

{morse}007{/morse}

{morse}314159{/morse}
