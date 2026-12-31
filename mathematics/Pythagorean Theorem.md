---
theme: default
version: 1.0
tags: [mathematics, geometry, trigonometry, reference]
plugins: [com.thoughtasylum.math]
---

# Pythagorean Theorem

For a **right triangle only**, with legs {math inline="true"}a, b{/math} and hypotenuse {math inline="true"}c{/math} (the side opposite the right angle, always the longest):

{math}a^2 + b^2 = c^2{/math}

<svg viewBox="0 0 220 160" xmlns="http://www.w3.org/2000/svg" style="max-width:280px">
  <polygon points="20,140 180,140 180,30" fill="none" stroke="currentColor" stroke-width="2"/>
  <rect x="165" y="125" width="15" height="15" fill="none" stroke="currentColor"/>
  <text x="95" y="155" font-size="13" fill="currentColor">b</text>
  <text x="188" y="90" font-size="13" fill="currentColor">a</text>
  <text x="90" y="80" font-size="13" fill="currentColor">c</text>
</svg>

It requires a right angle to hold — for any other triangle, use the law of cosines instead (`c² = a² + b² − 2ab·cos C`, which reduces to Pythagoras when {math inline="true"}C = 90°{/math} and the last term drops out).

## Distance formula (2D and 3D)

Pythagoras applied to the horizontal and vertical separation between two points gives the straight-line distance between them. In 2D, for points {math inline="true"}(x_1, y_1){/math} and {math inline="true"}(x_2, y_2){/math}:

{math}d = \sqrt{(x_2-x_1)^2 + (y_2-y_1)^2}{/math}

Extending to 3D just adds a third perpendicular leg for the {math inline="true"}z{/math} separation — apply Pythagoras twice (once in the {math inline="true"}xy{/math} plane, then again between that result and the {math inline="true"}z{/math} difference):

{math}d = \sqrt{(x_2-x_1)^2 + (y_2-y_1)^2 + (z_2-z_1)^2}{/math}

## Common Pythagorean triples

Integer side lengths that satisfy {math inline="true"}a^2+b^2=c^2{/math} exactly — handy for spotting a right triangle, or checking a diagonal, without a calculator.

| a   | b   | c   |
| :-- | :-- | :-- |
| 3   | 4   | 5   |
| 5   | 12  | 13  |
| 8   | 15  | 17  |
| 7   | 24  | 25  |
| 20  | 21  | 29  |
| 9   | 40  | 41  |

- 3-4-5 is the smallest and most common.
- Any multiples will also work, e.g. 6-8-10, 9-12-15.

## Converse: is a triangle right, acute, or obtuse?

Given three side lengths, sort them so {math inline="true"}c{/math} is the longest, then compare {math inline="true"}c^2{/math} to {math inline="true"}a^2+b^2{/math}:

| Comparison                               | Triangle is              |
| :--------------------------------------- | :----------------------- |
| {math inline="true"}c^2 = a^2+b^2{/math} | Right                    |
| {math inline="true"}c^2 < a^2+b^2{/math} | Acute (all angles < 90°) |
| {math inline="true"}c^2 > a^2+b^2{/math} | Obtuse (one angle > 90°) |

### Worked example

Sides 7, 8, 11 — longest is 11: {math inline="true"}11^2 = 121{/math} vs. {math inline="true"}7^2+8^2 = 49+64 = 113{/math}. Since {math inline="true"}121 > 113{/math}, the triangle is obtuse.
