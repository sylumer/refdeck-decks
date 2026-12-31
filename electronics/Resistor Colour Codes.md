---
theme: default
version: 1.0
tags: [electronics, resistor, reference]
plugins: [com.thoughtasylum.resistor]
---

# Resistor Colour Codes

Reading fixed axial-lead resistor values from their colour bands. Covers the standard 4-band and 5-band schemes, tolerance/temperature-coefficient bands, and the mnemonic.

## Digit values by colour

| Swatch                                                                                                                                                                                               | Colour | Digit | Multiplier          | Tolerance  | Temp. coefficient (ppm/°C) |
| :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | :----- | :---: | :------------------ | :--------- | :------------------------- |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#26221f;border:1px solid rgba(127,127,127,.4)"></span>                                                           | Black  | 0     | ×1                  | —          | 250                        |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#7a4a2a;border:1px solid rgba(127,127,127,.4)"></span>                                                           | Brown  | 1     | ×10                 | ±1% (F)    | 100                        |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#d1382c;border:1px solid rgba(127,127,127,.4)"></span>                                                           | Red    | 2     | ×100                | ±2% (G)    | 50                         |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#e8792a;border:1px solid rgba(127,127,127,.4)"></span>                                                           | Orange | 3     | ×1,000 (1K)         | ±0.05% (W) | 15                         |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#f0d030;border:1px solid rgba(127,127,127,.4)"></span>                                                           | Yellow | 4     | ×10,000 (10K)       | ±0.02% (P) | 25                         |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#3f9142;border:1px solid rgba(127,127,127,.4)"></span>                                                           | Green  | 5     | ×100,000 (100K)     | ±0.5% (D)  | 20                         |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#3b6fc9;border:1px solid rgba(127,127,127,.4)"></span>                                                           | Blue   | 6     | ×1,000,000 (1M)     | ±0.25% (C) | 10                         |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#8b4fc4;border:1px solid rgba(127,127,127,.4)"></span>                                                           | Violet | 7     | ×10,000,000 (10M)   | ±0.1% (B)  | 5                          |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#8c8c8c;border:1px solid rgba(127,127,127,.4)"></span>                                                           | Grey   | 8     | ×100,000,000 (100M) | ±0.01% (L) | 1                          |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#f5f5f0;border:1px solid rgba(127,127,127,.4)"></span>                                                           | White  | 9     | ×1,000,000,000 (1G) | —          | —                          |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#cfa227;border:1px solid rgba(127,127,127,.4)"></span>                                                           | Gold   | —     | ×0.1                | ±5% (J)    | —                          |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#c8c8c8;border:1px solid rgba(127,127,127,.4)"></span>                                                           | Silver | —     | ×0.01               | ±10% (K)   | —                          |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#f2a0b9;border:1px solid rgba(127,127,127,.4)"></span>                                                           | Pink   | —     | ×0.001              | —          | —                          |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:repeating-conic-gradient(#bbb 0% 25%,#eee 0% 50%) 0 0/0.5em 0.5em;border:1px solid rgba(127,127,127,.4)"></span> | (none) | —     | —                   | ±20% (M)   | —                          |

These are the values from IEC 60062:2016. That edition gave grey, orange and yellow their current tolerances, and added pink.

## Build one, or read one — interactively

Click swatches to set each band and watch the value update, or type a resistance below the resistor and watch the bands set themselves. Switch between 4/5/6-band mode, or hit "Randomise" to quiz yourself on a random resistor before revealing the answer.

{resistor bands="4" value="27k" tolerance="5"}This is the 4-band 27kΩ example below, live.{/resistor}

## 4-band resistors (most common)

`[Digit 1] [Digit 2] [Multiplier] [Tolerance]`

```
Red   Violet   Orange   Gold
 2       7       ×1000    ±5%
       = 27,000 Ω (27kΩ) ±5%
```

## 5-band resistors (precision)

`[Digit 1] [Digit 2] [Digit 3] [Multiplier] [Tolerance]`

```
Brown  Black  Black  Red    Brown
  1      0      0    ×100    ±1%
       = 10,000 Ω (10kΩ) ±1%
```

{resistor bands="5" value="10k" tolerance="1"}The 5-band 10kΩ example above, live.{/resistor}

## 6-band resistors (with temp. coefficient)

Same as 5-band, plus a 6th band for the temperature coefficient (ppm/°C) — see the last column of the digit table above.

{resistor bands="6" value="4k7" tolerance="1"}A 6-band precision resistor with its temp. coefficient band.{/resistor}

## Older resistors

Before the 2016 edition, orange, yellow and pink were not standard tolerance or multiplier colours, and some makers used **grey for ±0.05%**. Some still do, so check the datasheet if a grey tolerance band matters.

{resistor bands="5" value="10k" tolerance="0.05" legacy="true"}An older 10kΩ ±0.05% resistor, with a grey tolerance band. A new one would use orange.{/resistor}

Some high-voltage resistors also use yellow in place of gold (±5%) and grey in place of silver (±10%), to keep metal particles out of the coating.

## Reading direction

Orient the resistor so the tolerance band (typically gold or silver, standing apart from the tighter digit-band cluster) is on the **right** — read left to right from there. If unsure, the gap between the multiplier and tolerance bands is usually wider than between the digit bands.

## Mnemonic (digits 0–9)

| Black     | Brown     | Red      | Orange | Yellow     | Green     | Blue       | Violet   | Grey     | White    |
| --------- | --------- | -------- | ------ | ---------- | --------- | ---------- | -------- | -------- | -------- |
| **B**lack | **B**ears | **R**oar | **O**n | **Y**onder | **G**reen | **B**anks, | **V**ery | **G**ood | **W**ine |

## Quick multiplier sanity check

| Swatch                                                                                                                                     | Multiplier colour | Zeros added |
| :----------------------------------------------------------------------------------------------------------------------------------------- | :---------------- | :---------- |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#26221f;border:1px solid rgba(127,127,127,.4)"></span> | Black             | 0           |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#7a4a2a;border:1px solid rgba(127,127,127,.4)"></span> | Brown             | 1           |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#d1382c;border:1px solid rgba(127,127,127,.4)"></span> | Red               | 2           |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#e8792a;border:1px solid rgba(127,127,127,.4)"></span> | Orange            | 3           |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#f0d030;border:1px solid rgba(127,127,127,.4)"></span> | Yellow            | 4           |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#3f9142;border:1px solid rgba(127,127,127,.4)"></span> | Green             | 5           |
| <span style="display:inline-block;width:1em;height:1em;border-radius:50%;background:#3b6fc9;border:1px solid rgba(127,127,127,.4)"></span> | Blue              | 6           |

## Common preferred values (E12 series, ±10%)

`1.0, 1.2, 1.5, 1.8, 2.2, 2.7, 3.3, 3.9, 4.7, 5.6, 6.8, 8.2` (×10ⁿ) — why you'll see a 4.7kΩ resistor far more often than a 4.5kΩ one; values are drawn from a standardised preferred-number series, not arbitrary.
