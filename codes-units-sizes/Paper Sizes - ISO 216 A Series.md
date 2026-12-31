---
theme: default
version: 1.0
tags: [paper, iso, reference, standards]
---

# Paper Sizes — ISO 216 A Series

The international standard (ISO 216) used almost everywhere except the US, Canada, and a handful of other countries. A4 is the everyday "letter-equivalent" size.

## The halving rule

Every A size has the same aspect ratio, `1 : √2` (≈ `1 : 1.4142`) — the one ratio where cutting a sheet in half across its long edge produces two sheets of the *same* ratio, one size down. Fold an A3 sheet in half and you get two A4 sheets; fold an A4 in half and you get two A5 sheets, and so on in both directions. A0 is defined as the sheet with exactly 1 m² of area at that ratio; every other size follows purely from repeated halving/doubling.

## Visual comparison, A0–A6 (to scale)

<svg viewBox="0 0 320 400" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:360px;font-family:-apple-system,sans-serif;">
  <g fill="none" stroke-width="2">
    <rect x="20" y="27.1" width="235.5" height="332.9" stroke="#c94f4f"/>
    <rect x="20" y="124.5" width="166.3" height="235.5" stroke="#e8a24a"/>
    <rect x="20" y="193.7" width="117.6" height="166.3" stroke="#e0c92e"/>
    <rect x="20" y="242.4" width="83.2" height="117.6" stroke="#5aa66a"/>
    <rect x="20" y="276.8" width="58.8" height="83.2" stroke="#3a8fc9"/>
    <rect x="20" y="301.2" width="41.4" height="58.8" stroke="#7d4fc9"/>
    <rect x="20" y="318.6" width="29.4" height="41.4" stroke="#b23a9c"/>
  </g>
  <g font-size="11" font-weight="600">
    <text x="248" y="40" fill="#c94f4f" text-anchor="end">A0</text>
    <text x="179" y="137" fill="#e8a24a" text-anchor="end">A1</text>
    <text x="130" y="206" fill="#a89000" text-anchor="end">A2</text>
    <text x="96" y="255" fill="#5aa66a" text-anchor="end">A3</text>
    <text x="71" y="289" fill="#3a8fc9" text-anchor="end">A4</text>
    <text x="54" y="313" fill="#7d4fc9" text-anchor="end">A5</text>
    <text x="42" y="331" fill="#b23a9c" text-anchor="end">A6</text>
  </g>
  <line x1="10" y1="360" x2="300" y2="360" stroke="#ccc"/>
</svg>

## Full A series

| Size | mm           | inches        | Common use                                 |
| :--- | :----------- | :------------ | :----------------------------------------- |
| A0   | `841 × 1189` | `33.1 × 46.8` | Large posters, technical drawings          |
| A1   | `594 × 841`  | `23.4 × 33.1` | Posters, flip charts                       |
| A2   | `420 × 594`  | `16.5 × 23.4` | Posters, architectural drawings            |
| A3   | `297 × 420`  | `11.7 × 16.5` | Spreadsheets, drawings, tabloid-equivalent |
| A4   | `210 × 297`  | `8.3 × 11.7`  | Letters, documents — the everyday sheet    |
| A5   | `148 × 210`  | `5.8 × 8.3`   | Notepads, flyers, booklets                 |
| A6   | `105 × 148`  | `4.1 × 5.8`   | Postcards                                  |
| A7   | `74 × 105`   | `2.9 × 4.1`   | Small notepads                             |
| A8   | `52 × 74`    | `2.0 × 2.9`   | Playing-card-sized                         |
| A9   | `37 × 52`    | `1.5 × 2.0`   | Rarely seen in practice                    |
| A10  | `26 × 37`    | `1.0 × 1.5`   | Rarely seen in practice                    |

## Notes

- A4 is the de facto "default paper size" outside North America — the direct counterpart to US Letter, though not the same dimensions (A4 is narrower and longer).
- Printer/scanner defaults, browser print dialogs, and office software almost always offer A4 and Letter side by side for exactly this reason.
- The **B series** (intermediate sizes) and **C series** (matching envelopes) are built on the same halving logic.
