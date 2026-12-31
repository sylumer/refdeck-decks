---
theme: default
version: 1.0
tags: [mathematics, geometry, volume, reference]
plugins: [com.thoughtasylum.math]
---

# 3D Shape Volume

Volume formulas for common solids.

| Shape                  | Formula                                              | Variables                                                                                                                                                          |
| :--------------------- | :--------------------------------------------------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Cube                   | {math inline="true"}V = s^3{/math}                   | {math inline="true"}s{/math} = side length                                                                                                                         |
| Rectangular prism      | {math inline="true"}V = lwh{/math}                   | {math inline="true"}l{/math} = length, {math inline="true"}w{/math} = width, {math inline="true"}h{/math} = height                                                 |
| Cylinder               | {math inline="true"}V = \pi r^2 h{/math}             | {math inline="true"}r{/math} = radius, {math inline="true"}h{/math} = height                                                                                       |
| Cone                   | {math inline="true"}V = \tfrac13 \pi r^2 h{/math}    | {math inline="true"}r{/math} = base radius, {math inline="true"}h{/math} = perpendicular (vertical) height                                                         |
| Sphere                 | {math inline="true"}V = \tfrac43 \pi r^3{/math}      | {math inline="true"}r{/math} = radius                                                                                                                              |
| Pyramid (square base)  | {math inline="true"}V = \tfrac13 s^2 h{/math}        | {math inline="true"}s{/math} = base side length, {math inline="true"}h{/math} = perpendicular height                                                               |
| Pyramid (general base) | {math inline="true"}V = \tfrac13 B h{/math}          | {math inline="true"}B{/math} = area of the base, {math inline="true"}h{/math} = perpendicular height from base to apex                                             |
| Triangular prism       | {math inline="true"}V = A_{\triangle} \cdot l{/math} | {math inline="true"}A_{\triangle}{/math} = area of the triangular cross-section, {math inline="true"}l{/math} = length (distance between the two triangular faces) |

## Notes

- A cone and a pyramid are both {math inline="true"}\tfrac13 \times{/math} base area {math inline="true"}\times{/math} height — a cone is just a pyramid with a circular base. Any prism (rectangular, triangular, or otherwise) is simply base area {math inline="true"}\times{/math} length, with no {math inline="true"}\tfrac13{/math} factor, because its cross-section doesn't taper.
- For any pyramid or cone, height means the **perpendicular** distance from base to apex, not the slant length along a face/side — mixing those up is the single most common error.
- A hemisphere (half sphere) is {math inline="true"}V = \tfrac23 \pi r^3{/math}.

## Worked example

Cone with base radius 3 cm and height 8 cm:

{math}V = \tfrac13 \pi (3)^2 (8) = \tfrac13 \pi (72) = 24\pi \approx 75.40 \text{ cm}^3{/math}
