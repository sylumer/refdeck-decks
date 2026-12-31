---
theme: default
version: 1.0
tags: [mathematics, algebra, reference]
plugins: [com.thoughtasylum.math]
---

# Quadratic Equations

## The quadratic formula

{math}x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}{/math}

Works for any quadratic, always. Plug in {math inline="true"}a{/math}, {math inline="true"}b{/math}, {math inline="true"}c{/math} directly from {math inline="true"}ax^2+bx+c=0{/math}.

### Worked example

Solve {math inline="true"}2x^2 + 5x - 3 = 0{/math} ({math inline="true"}a=2, b=5, c=-3{/math}):

{math}x = \frac{-5 \pm \sqrt{25 - 4(2)(-3)}}{4} = \frac{-5 \pm \sqrt{49}}{4} = \frac{-5 \pm 7}{4}{/math}

So {math inline="true"}x = \tfrac{2}{4} = \tfrac12{/math} or {math inline="true"}x = \tfrac{-12}{4} = -3{/math}.

## The discriminant

{math inline="true"}\Delta = b^2-4ac{/math} — the part under the square root — tells you what kind of roots to expect before you finish solving:

| Discriminant                          | Roots                                    |
| :------------------------------------ | :--------------------------------------- |
| {math inline="true"}\Delta > 0{/math} | Two distinct real roots                  |
| {math inline="true"}\Delta = 0{/math} | One repeated real root (a double root)   |
| {math inline="true"}\Delta < 0{/math} | No real roots — a complex conjugate pair |

## Completing the square

A method, not just a formula — rewrite {math inline="true"}ax^2+bx+c=0{/math} as a perfect square plus a constant, then unwind it with a square root.

**Steps:**

1. Divide every term by {math inline="true"}a{/math} so the leading coefficient is 1.
2. Move the constant term to the right-hand side.
3. Take half the coefficient of {math inline="true"}x{/math}, square it, and add that value to both sides.
4. The left side is now a perfect square trinomial — factor it as {math inline="true"}(x+k)^2{/math}.
5. Take the square root of both sides (± on the right) and solve for {math inline="true"}x{/math}.

### Worked example

Solve {math inline="true"}x^2 + 6x - 7 = 0{/math}:

{math}x^2 + 6x = 7{/math}

Half of 6 is 3, and {math inline="true"}3^2 = 9{/math} — add 9 to both sides:

{math}x^2 + 6x + 9 = 16{/math}

{math}(x+3)^2 = 16{/math}

{math}x + 3 = \pm 4 \;\Rightarrow\; x = 1 \text{ or } x = -7{/math}

(This is also exactly how the quadratic formula itself is derived — completing the square on the general {math inline="true"}ax^2+bx+c=0{/math} and solving for {math inline="true"}x{/math} produces the formula above.)

## Difference of squares

{math}a^2-b^2=(a+b)(a-b){/math}

Recognisable whenever an expression is **one perfect square minus another**, with no middle term — e.g. {math inline="true"}x^2 - 25{/math}, {math inline="true"}9x^2 - 16{/math}, {math inline="true"}4x^2 - 9y^2{/math}. It's the fastest route to factoring (and hence solving) those specific cases — no formula or completing-the-square needed.

### Worked example

Solve {math inline="true"}x^2 - 49 = 0{/math}:

{math}x^2 - 49 = (x+7)(x-7) = 0 \;\Rightarrow\; x = -7 \text{ or } x = 7{/math}
