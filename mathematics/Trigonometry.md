---
theme: default
version: 1.0
tags: [mathematics, trigonometry, geometry, reference]
plugins: [com.thoughtasylum.math]
---

# Trigonometry

## SOH-CAH-TOA

For a right triangle with reference angle {math inline="true"}\theta{/math}, hypotenuse the side opposite the right angle, opposite the side across from {math inline="true"}\theta{/math}, and adjacent the remaining side:

| Ratio   | Formula                                                                            | Mnemonic |
| :------ | :--------------------------------------------------------------------------------- | :------- |
| Sine    | {math inline="true"}\sin\theta = \dfrac{\text{opposite}}{\text{hypotenuse}}{/math} | **S**OH  |
| Cosine  | {math inline="true"}\cos\theta = \dfrac{\text{adjacent}}{\text{hypotenuse}}{/math} | **C**AH  |
| Tangent | {math inline="true"}\tan\theta = \dfrac{\text{opposite}}{\text{adjacent}}{/math}   | **T**OA  |

Reciprocals: {math inline="true"}\csc\theta = 1/\sin\theta{/math}, {math inline="true"}\sec\theta = 1/\cos\theta{/math}, {math inline="true"}\cot\theta = 1/\tan\theta{/math}. Also {math inline="true"}\tan\theta = \sin\theta / \cos\theta{/math}.

## Radians vs. degrees

{math}\text{radians} = \text{degrees} \times \frac{\pi}{180}, \qquad \text{degrees} = \text{radians} \times \frac{180}{\pi}{/math}

A full turn is {math inline="true"}360°{/math} or {math inline="true"}2\pi{/math} radians. One radian ≈ 57.30°.

## The unit circle

Values of sin/cos/tan at the common angles, on a circle of radius 1 centred at the origin.

| Degrees | Radians                           | {math inline="true"}\sin{/math}     | {math inline="true"}\cos{/math}     | {math inline="true"}\tan{/math}     |
| :------ | :-------------------------------- | :---------------------------------- | :---------------------------------- | :---------------------------------- |
| 0°      | 0                                 | 0                                   | 1                                   | 0                                   |
| 30°     | {math inline="true"}\pi/6{/math}  | 1/2                                 | {math inline="true"}\sqrt3/2{/math} | {math inline="true"}1/\sqrt3{/math} |
| 45°     | {math inline="true"}\pi/4{/math}  | {math inline="true"}\sqrt2/2{/math} | {math inline="true"}\sqrt2/2{/math} | 1                                   |
| 60°     | {math inline="true"}\pi/3{/math}  | {math inline="true"}\sqrt3/2{/math} | 1/2                                 | {math inline="true"}\sqrt3{/math}   |
| 90°     | {math inline="true"}\pi/2{/math}  | 1                                   | 0                                   | undefined                           |
| 180°    | {math inline="true"}\pi{/math}    | 0                                   | -1                                  | 0                                   |
| 270°    | {math inline="true"}3\pi/2{/math} | -1                                  | 0                                   | undefined                           |
| 360°    | {math inline="true"}2\pi{/math}   | 0                                   | 1                                   | 0                                   |

<svg viewBox="0 0 260 220" xmlns="http://www.w3.org/2000/svg" style="max-width:307px">
  <circle cx="110" cy="110" r="90" fill="none" stroke="currentColor" stroke-opacity="0.5"/>
  <line x1="10" y1="110" x2="210" y2="110" stroke="currentColor" stroke-opacity="0.3"/>
  <line x1="110" y1="10" x2="110" y2="210" stroke="currentColor" stroke-opacity="0.3"/>
  <line x1="110" y1="110" x2="173.6" y2="46.4" stroke="currentColor" stroke-width="2"/>
  <circle cx="173.6" cy="46.4" r="3" fill="currentColor"/>
  <text x="178" y="42" font-size="11" fill="currentColor">(cosθ, sinθ)</text>
  <text x="130" y="104" font-size="11" fill="currentColor">θ</text>
</svg>

Signs by quadrant (CAST rule, going anticlockwise from quadrant I): **A**ll positive in QI, **S**in (and csc) positive in QII, **T**an (and cot) positive in QIII, **C**os (and sec) positive in QIV.

## Pythagorean identity

{math}\sin^2\theta + \cos^2\theta = 1{/math}

Divide through by {math inline="true"}\cos^2\theta{/math} or {math inline="true"}\sin^2\theta{/math} for the two variants:

{math}1 + \tan^2\theta = \sec^2\theta{/math}

{math}1 + \cot^2\theta = \csc^2\theta{/math}

## Non-right triangles

Label a triangle's angles {math inline="true"}A, B, C{/math} with the sides opposite them {math inline="true"}a, b, c{/math}.

**Law of sines** — use when you know two angles and a side (AAS/ASA), or two sides and a non-included angle (SSA, watch for the ambiguous case):

{math}\frac{a}{\sin A} = \frac{b}{\sin B} = \frac{c}{\sin C}{/math}

**Law of cosines** — use when you know all three sides (SSS), or two sides and the included angle (SAS). Generalises Pythagoras (set {math inline="true"}C = 90°{/math} and the last term vanishes):

{math}c^2 = a^2 + b^2 - 2ab\cos C{/math}

Rearranged to solve for an angle from three known sides:

{math}\cos C = \frac{a^2 + b^2 - c^2}{2ab}{/math}

### Worked example

Triangle with {math inline="true"}a = 7{/math}, {math inline="true"}b = 9{/math}, included angle {math inline="true"}C = 40°{/math}. Find {math inline="true"}c{/math}:

{math}c^2 = 7^2 + 9^2 - 2(7)(9)\cos 40° \approx 49 + 81 - 96.5 = 33.5 \;\Rightarrow\; c \approx 5.79{/math}
