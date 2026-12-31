---
theme: default
version: 1.0
tags: [mathematics, geometry, perimeter, reference]
plugins: [com.thoughtasylum.math]
---

# 2D Shape Perimeter

Perimeter (and circumference) formulas for common flat shapes.

| Shape                                    | Formula                                                                           | Variables                                                                                      |
| :--------------------------------------- | :-------------------------------------------------------------------------------- | :--------------------------------------------------------------------------------------------- |
| Square                                   | {math inline="true"}P = 4s{/math}                                                 | {math inline="true"}s{/math} = side length                                                     |
| Rectangle                                | {math inline="true"}P = 2(l+w){/math}                                             | {math inline="true"}l{/math} = length, {math inline="true"}w{/math} = width                    |
| Triangle                                 | {math inline="true"}P = a+b+c{/math}                                              | {math inline="true"}a,b,c{/math} = side lengths                                                |
| Parallelogram                            | {math inline="true"}P = 2(a+b){/math}                                             | {math inline="true"}a,b{/math} = lengths of adjacent sides                                     |
| Trapezium                                | {math inline="true"}P = a+b+c+d{/math}                                            | {math inline="true"}a,b{/math} = parallel sides, {math inline="true"}c,d{/math} = the two legs |
| Circle (circumference)                   | {math inline="true"}C = 2\pi r = \pi d{/math}                                     | {math inline="true"}r{/math} = radius, {math inline="true"}d{/math} = diameter                 |
| Ellipse (Ramanujan approx.)              | {math inline="true"}C \approx \pi\left[3(a+b) - \sqrt{(3a+b)(a+3b)}\right]{/math} | {math inline="true"}a, b{/math} = semi-major and semi-minor axes                               |
| Regular {math inline="true"}n{/math}-gon | {math inline="true"}P = ns{/math}                                                 | {math inline="true"}n{/math} = number of sides, {math inline="true"}s{/math} = side length     |

## The ellipse is the odd one out

Unlike every other shape here, an ellipse's exact circumference has **no simple closed-form formula** — it's an elliptic integral of the second kind, which can't be written using elementary functions. The Ramanujan approximation above is extremely accurate (error is vanishingly small even for fairly eccentric ellipses) and is the standard practical stand-in.

## Worked example

Ellipse with semi-major axis {math inline="true"}a = 5{/math}, semi-minor axis {math inline="true"}b = 3{/math}:

{math}C \approx \pi\left[3(5+3) - \sqrt{(15+3)(5+9)}\right] = \pi\left[24 - \sqrt{252}\right] \approx \pi(24 - 15.87) \approx 25.53{/math}

Compare to a circle of the same average radius ({math inline="true"}2\pi \cdot 4 \approx 25.13{/math}) — close, but not equal, because circumference doesn't scale linearly with the mean of the axes.
