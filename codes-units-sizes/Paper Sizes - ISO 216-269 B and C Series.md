---
theme: default
version: 1.0
tags: [paper, iso, envelope, reference, standards]
---

# Paper Sizes — ISO 216/269 B and C Series

Companions to the A series of paper sizes. B for sizes that fall *between* consecutive A sizes, and C for the envelopes built to fit A-series sheets.

## B series — intermediate sizes

The same `1 : √2` aspect ratio as A, but each `Bn` is the *geometric mean* of `An` and `A(n-1)` — a size that sits between two A sizes when neither is quite right. Used for things like passports, some books, and large-format posters/wall charts.

| Size | mm            | inches        | Common use                              |
| :--- | :------------ | :------------ | :-------------------------------------- |
| B0   | `1000 × 1414` | `39.4 × 55.7` | Very large posters                      |
| B1   | `707 × 1000`  | `27.8 × 39.4` | Posters                                 |
| B2   | `500 × 707`   | `19.7 × 27.8` | Posters                                 |
| B3   | `353 × 500`   | `13.9 × 19.7` | —                                       |
| B4   | `250 × 353`   | `9.8 × 13.9`  | Some newspapers, folders                |
| B5   | `176 × 250`   | `6.9 × 9.8`   | Books, notebooks, some manga/paperbacks |
| B6   | `125 × 176`   | `4.9 × 6.9`   | Books, greeting cards                   |
| B7   | `88 × 125`    | `3.5 × 4.9`   | Passports                               |
| B8   | `62 × 88`     | `2.4 × 3.5`   | —                                       |

## C series — envelopes for A-series paper

Sits size-wise between the A and B series of the *same* number, sized so an unfolded (or evenly folded) A-series sheet drops straight into the matching C envelope.

| Size | mm          | inches       | Fits                                                                                                                                                           |
|:-----|:------------|:-------------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| C4   | `229 × 324` | `9.0 × 12.8` | A4 flat (unfolded)                                                                                                                                             |
| C5   | `162 × 229` | `6.4 × 9.0`  | A4 folded in half, or A5 flat                                                                                                                                  |
| C6   | `114 × 162` | `4.5 × 6.4`  | A4 folded in quarters, or A6 flat                                                                                                                              |
| C7/6 | `81 × 162`  | `3.2 × 6.4`  | A5 folded in thirds                                                                                                                                            |
| DL   | `110 × 220` | `4.3 × 8.7`  | A4 folded in thirds (the everyday business-letter envelope — technically a "DL" size, not part of the numbered C series, but built for the exact same purpose) |

## Envelope-fits-sheet, to scale

<svg viewBox="0 0 300 130" xmlns="http://www.w3.org/2000/svg" style="width:100%;max-width:340px;font-family:-apple-system,sans-serif;">
  <g font-size="9" text-anchor="middle">
    <rect x="20" y="19" width="57.25" height="81" fill="none" stroke="#999" stroke-dasharray="3,2"/>
    <rect x="22.4" y="26" width="52.5" height="74.25" fill="none" stroke="#3a8fc9" stroke-width="1.5"/>
    <rect x="26" y="104" width="44" height="13" rx="2" fill="#f2f2f2"/>
    <text x="48" y="113" fill="#222">C4 / A4</text>
    <rect x="140" y="42.75" width="40.5" height="57.25" fill="none" stroke="#999" stroke-dasharray="3,2"/>
    <rect x="141.75" y="47.5" width="37" height="52.5" fill="none" stroke="#5aa66a" stroke-width="1.5"/>
    <rect x="138" y="104" width="44" height="13" rx="2" fill="#f2f2f2"/>
    <text x="160" y="113" fill="#222">C5 / A5</text>
    <rect x="240" y="59.5" width="28.5" height="40.5" fill="none" stroke="#999" stroke-dasharray="3,2"/>
    <rect x="240.75" y="63" width="26.25" height="37" fill="none" stroke="#c94f4f" stroke-width="1.5"/>
    <rect x="232" y="104" width="44" height="13" rx="2" fill="#f2f2f2"/>
    <text x="254" y="113" fill="#222">C6 / A6</text>
  </g>
  <line x1="10" y1="100" x2="290" y2="100" stroke="#ddd"/>
</svg>

- Dashed outline = envelope
- Solid outline = the A-series sheet it's sized for.
