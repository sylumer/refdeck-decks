---
theme: default
version: 1.0
tags: [paper, us, ansi, reference, standards]
---

# Paper Sizes — North America (US Letter/Legal/ANSI)

The US, Canada, and a few other countries use a set of sizes unrelated to ISO 216 — the everyday sizes have no shared aspect ratio and no simple halving relationship, unlike the A/B/C series.

## Letter vs. A4, to scale

The single most common size mismatch people run into — a document formatted for one clips or leaves extra margin on the other:

<svg viewBox="0 0 200 186" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:220px;font-family:-apple-system,sans-serif;">
  <rect x="20" y="20" width="108" height="139.7" fill="none" stroke="#3a8fc9" stroke-width="2"/>
  <rect x="20" y="20" width="105" height="148.5" fill="none" stroke="#c94f4f" stroke-width="2" stroke-dasharray="4,2"/>
  <text x="132" y="30" font-size="10" fill="#3a8fc9">Letter</text>
  <text x="132" y="170" font-size="10" fill="#c94f4f">A4 (taller,</text>
  <text x="132" y="181" font-size="10" fill="#c94f4f">narrower)</text>
</svg>

US Letter is wider and shorter than A4; A4 is narrower and taller than Letter. Neither contains the other, so scaling one to "fit" the other always crops or adds a margin somewhere.

## Everyday US sizes

| Size              | inches     | mm          | Common use                                                                   |
|:------------------|:-----------|:------------|:-----------------------------------------------------------------------------|
| Junior Legal      | `8 × 5`    | `203 × 127` | Notepads                                                                     |
| Letter            | `8.5 × 11` | `216 × 279` | Everyday documents (the US/Canada equivalent of A4)                          |
| Government-Letter | `8 × 10.5` | `203 × 267` | US federal government forms (legacy; largely phased out in favour of Letter) |
| Legal             | `8.5 × 14` | `216 × 356` | Legal documents, contracts                                                   |
| Tabloid / Ledger  | `11 × 17`  | `279 × 432` | Newspapers, spreadsheets, large tables, posters                              |

Tabloid and Ledger are the same physical sheet — "Tabloid" when used portrait, "Ledger" when used landscape; the name just describes orientation of use, not a different size.

## ANSI series (engineering drawing sizes)

Each ANSI letter size is built by doubling the short side of the previous one, as if placing two sheets side by side along their long edges (much like the ISO series, but starting from Letter instead of a defined-by-area A0):

| Size   | inches     | Equivalent to  |
| :----- | :--------- | :------------- |
| ANSI A | `8.5 × 11` | Letter         |
| ANSI B | `11 × 17`  | Tabloid/Ledger |
| ANSI C | `17 × 22`  | —              |
| ANSI D | `22 × 34`  | —              |
| ANSI E | `34 × 44`  | —              |

## Notes

- Unlike ISO's A series, the everyday sizes don't share a common aspect ratio — Letter is `1 : 1.294`, Legal is `1 : 1.647`, Tabloid is `1 : 1.545`. Scaling a Letter document up doesn't cleanly give you a Legal or Tabloid page the way A4→A3 does.
- "8½ × 11" (Letter) is so embedded in US software/printer defaults that it's often just called "standard" or "regular" paper size without qualification.
