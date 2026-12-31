---
theme: default
version: 1.0
tags: [mathematics, geometry, area, reference]
plugins: [com.thoughtasylum.math]
---

# 2D Shape Area

Area formulas for common flat shapes.

| Shape                                    | Formula                                                                         | Variables                                                                                                                            |
| :--------------------------------------- | :------------------------------------------------------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------- |
| Square                                   | {math inline="true"}A = s^2{/math}                                              | {math inline="true"}s{/math} = side length                                                                                           |
| Rectangle                                | {math inline="true"}A = lw{/math}                                               | {math inline="true"}l{/math} = length, {math inline="true"}w{/math} = width                                                          |
| Triangle (base-height)                   | {math inline="true"}A = \tfrac12 bh{/math}                                      | {math inline="true"}b{/math} = base, {math inline="true"}h{/math} = perpendicular height to that base                                |
| Triangle (Heron's formula)               | {math inline="true"}A = \sqrt{s(s-a)(s-b)(s-c)}{/math}                          | {math inline="true"}a,b,c{/math} = side lengths, {math inline="true"}s = \tfrac12(a+b+c){/math} (semi-perimeter)                     |
| Parallelogram                            | {math inline="true"}A = bh{/math}                                               | {math inline="true"}b{/math} = base, {math inline="true"}h{/math} = perpendicular height                                             |
| Trapezium                                | {math inline="true"}A = \tfrac12(a+b)h{/math}                                   | {math inline="true"}a,b{/math} = lengths of the two parallel sides, {math inline="true"}h{/math} = perpendicular height between them |
| Circle                                   | {math inline="true"}A = \pi r^2{/math}                                          | {math inline="true"}r{/math} = radius                                                                                                |
| Ellipse                                  | {math inline="true"}A = \pi a b{/math}                                          | {math inline="true"}a, b{/math} = semi-major and semi-minor axes                                                                     |
| Regular {math inline="true"}n{/math}-gon | {math inline="true"}A = \tfrac14 n s^2 \cot\!\left(\dfrac{\pi}{n}\right){/math} | {math inline="true"}n{/math} = number of sides, {math inline="true"}s{/math} = side length                                           |
| Sector of a circle                       | {math inline="true"}A = \tfrac12 r^2 \theta{/math}                              | {math inline="true"}r{/math} = radius, {math inline="true"}\theta{/math} = angle in **radians**                                      |

Sector area in degrees: {math inline="true"}A = \dfrac{\theta}{360°}\pi r^2{/math}.

## Worked examples

**Heron's formula**, triangle with sides 5, 6, 7:

{math}s = \frac{5+6+7}{2} = 9 \;\Rightarrow\; A = \sqrt{9(9-5)(9-6)(9-7)} = \sqrt{9 \cdot 4 \cdot 3 \cdot 2} = \sqrt{216} \approx 14.70{/math}

**Regular hexagon** ({math inline="true"}n=6{/math}), side 4:

{math}A = \tfrac14 (6)(4^2)\cot(30°) = 24\cot(30°) = 24\sqrt3 \approx 41.57{/math}

## Notes

- Heron's formula needs only the three side lengths — no height measurement required, which is why it's the go-to for a triangle given as SSS.
- The regular-polygon formula reduces to familiar cases: at {math inline="true"}n=4{/math} with side {math inline="true"}s{/math} it gives {math inline="true"}s^2{/math} (a square), and as {math inline="true"}n \to \infty{/math} with perimeter held fixed it approaches a circle's area.
- A circle is the {math inline="true"}n \to \infty{/math} limit of the regular polygon, and also the special case of an ellipse where {math inline="true"}a = b = r{/math}.
