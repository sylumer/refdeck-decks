---
theme: default
version: 1.0
tags: [mathematics, geometry, surface-area, reference]
plugins: [com.thoughtasylum.math]
---

# 3D Shape Surface Area

Total surface area formulas for common solids (every face/surface included, unless noted).

| Shape                   | Formula                                                                | Variables                                                                                                                                                                       |
| :---------------------- | :--------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Cube                    | {math inline="true"}SA = 6s^2{/math}                                   | {math inline="true"}s{/math} = side length                                                                                                                                      |
| Rectangular prism       | {math inline="true"}SA = 2(lw + lh + wh){/math}                        | {math inline="true"}l{/math} = length, {math inline="true"}w{/math} = width, {math inline="true"}h{/math} = height                                                              |
| Cylinder (total)        | {math inline="true"}SA = 2\pi r^2 + 2\pi r h{/math}                    | {math inline="true"}r{/math} = radius, {math inline="true"}h{/math} = height                                                                                                    |
| Cylinder (lateral only) | {math inline="true"}SA_{\text{lateral}} = 2\pi r h{/math}              | the curved side only, no end caps                                                                                                                                               |
| Cone (total)            | {math inline="true"}SA = \pi r^2 + \pi r \ell{/math}                   | {math inline="true"}r{/math} = base radius, {math inline="true"}\ell{/math} = slant height                                                                                      |
| Cone (lateral only)     | {math inline="true"}SA_{\text{lateral}} = \pi r \ell{/math}            | the curved side only, no base                                                                                                                                                   |
| Sphere                  | {math inline="true"}SA = 4\pi r^2{/math}                               | {math inline="true"}r{/math} = radius                                                                                                                                           |
| Pyramid (square base)   | {math inline="true"}SA = s^2 + 2s\ell{/math}                           | {math inline="true"}s{/math} = base side, {math inline="true"}\ell{/math} = slant height (apex to midpoint of a base edge)                                                      |
| Triangular prism        | {math inline="true"}SA = 2A_{\triangle} + P_{\triangle} \cdot l{/math} | {math inline="true"}A_{\triangle}{/math} = triangular cross-section area, {math inline="true"}P_{\triangle}{/math} = its perimeter, {math inline="true"}l{/math} = prism length |

## Total vs. lateral

- **Total surface area** includes every face (curved surface plus flat ends/base).
- **Lateral surface area** is the curved/side surface only, excluding the flat ends — use it when a shape is open-ended (a pipe, a tent) or when a problem explicitly asks for "the side" only.

## Slant vs. vertical height
For a cone or pyramid:

- **Slant height** {math inline="true"}\ell{/math} runs along the sloped face from the apex down to the base edge.
- **Vertical height** {math inline="true"}h{/math} is the perpendicular drop from apex to the base plane. Surface-area formulas need slant height; volume formulas need vertical height. They're related for a right cone by {math inline="true"}\ell = \sqrt{r^2 + h^2}{/math} (Pythagoras, since {math inline="true"}r{/math}, {math inline="true"}h{/math}, and {math inline="true"}\ell{/math} form a right triangle).

## Worked example

Cone with base radius 3 cm and vertical height 4 cm — find slant height, then total surface area:

{math}\ell = \sqrt{3^2 + 4^2} = \sqrt{25} = 5 \text{ cm}{/math}

{math}SA = \pi(3)^2 + \pi(3)(5) = 9\pi + 15\pi = 24\pi \approx 75.40 \text{ cm}^2{/math}
