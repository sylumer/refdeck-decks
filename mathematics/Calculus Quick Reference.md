---
theme: default
version: 1.0
tags: [math, calculus, derivatives, integrals, reference]
plugins: [com.thoughtasylum.math]
---

# Calculus Quick Reference

Differentiation and integration: rules and the common results.

## Derivatives

### Definition

The derivative of {math inline="true"}f(x){/math} is its instantaneous rate of change — the slope of the tangent line at a point, built from the slope of a secant line as the two points collapse together:

{math}f'(x) = \lim_{h \to 0} \frac{f(x+h) - f(x)}{h}{/math}

Notation: {math inline="true"}f'(x){/math}, {math inline="true"}\frac{dy}{dx}{/math}, and {math inline="true"}\frac{d}{dx}f(x){/math} all mean the same thing.

### Rules

| Rule              | Statement                                                                                      | When to use                                               |
| :---------------- | :--------------------------------------------------------------------------------------------- | :-------------------------------------------------------- |
| Power rule        | {math inline="true"}\frac{d}{dx}x^n = nx^{n-1}{/math}                                          | Any power of x, including negative/fractional             |
| Constant multiple | {math inline="true"}\frac{d}{dx}[c \cdot f(x)] = c \cdot f'(x){/math}                          | Pull constants out                                        |
| Sum/difference    | {math inline="true"}\frac{d}{dx}[f(x) \pm g(x)] = f'(x) \pm g'(x){/math}                       | Differentiate term by term                                |
| Product rule      | {math}\frac{d}{dx}[f(x)g(x)] = f'(x)g(x) + f(x)g'(x){/math}                                    | Two functions multiplied together                         |
| Quotient rule     | {math}\frac{d}{dx}\left[\frac{f(x)}{g(x)}\right] = \frac{f'(x)g(x) - f(x)g'(x)}{g(x)^2}{/math} | One function divided by another                           |
| Chain rule        | {math}\frac{d}{dx}f(g(x)) = f'(g(x)) \cdot g'(x){/math}                                        | A function nested inside another (the most-forgotten one) |

**Chain rule worked example**: differentiate {math inline="true"}\sin(3x^2){/math}. Outer function {math inline="true"}\sin(u){/math}, inner {math inline="true"}u = 3x^2{/math}:

{math}\frac{d}{dx}\sin(3x^2) = \cos(3x^2) \cdot 6x{/math}

### Common derivatives

| {math inline="true"}f(x){/math}         | {math inline="true"}f'(x){/math}                  |
| :-------------------------------------- | :------------------------------------------------ |
| {math inline="true"}c{/math} (constant) | {math inline="true"}0{/math}                      |
| {math inline="true"}x^n{/math}          | {math inline="true"}nx^{n-1}{/math}               |
| {math inline="true"}e^x{/math}          | {math inline="true"}e^x{/math}                    |
| {math inline="true"}a^x{/math}          | {math inline="true"}a^x \ln a{/math}              |
| {math inline="true"}\ln x{/math}        | {math inline="true"}\frac{1}{x}{/math}            |
| {math inline="true"}\log_a x{/math}     | {math inline="true"}\frac{1}{x \ln a}{/math}      |
| {math inline="true"}\sin x{/math}       | {math inline="true"}\cos x{/math}                 |
| {math inline="true"}\cos x{/math}       | {math inline="true"}-\sin x{/math}                |
| {math inline="true"}\tan x{/math}       | {math inline="true"}\sec^2 x{/math}               |
| {math inline="true"}\sec x{/math}       | {math inline="true"}\sec x \tan x{/math}          |
| {math inline="true"}\arcsin x{/math}    | {math inline="true"}\frac{1}{\sqrt{1-x^2}}{/math} |
| {math inline="true"}\arctan x{/math}    | {math inline="true"}\frac{1}{1+x^2}{/math}        |

## Integrals

### Definition

The (indefinite) integral is the antiderivative — a function {math inline="true"}F{/math} whose derivative gives back {math inline="true"}f{/math}, plus an arbitrary constant since any constant vanishes on differentiation:

{math}\int f(x)\,dx = F(x) + C \quad \text{where } F'(x) = f(x){/math}

The **definite** integral is the signed area between the curve and the x-axis over {math inline="true"}[a,b]{/math} — built as the limit of a sum of infinitely many, infinitely thin rectangles:

{math}\int_a^b f(x)\,dx = \lim_{n \to \infty} \sum_{i=1}^{n} f(x_i)\,\Delta x{/math}

### Common integrals

| {math inline="true"}f(x){/math}                                       | {math inline="true"}\int f(x)\,dx{/math}           |
| :-------------------------------------------------------------------- | :------------------------------------------------- |
| {math inline="true"}x^n{/math} ({math inline="true"}n \neq -1{/math}) | {math inline="true"}\frac{x^{n+1}}{n+1} + C{/math} |
| {math inline="true"}\frac{1}{x}{/math}                                | {math inline="true"}\ln|x| + C{/math}              |
| {math inline="true"}e^x{/math}                                        | {math inline="true"}e^x + C{/math}                 |
| {math inline="true"}a^x{/math}                                        | {math inline="true"}\frac{a^x}{\ln a} + C{/math}   |
| {math inline="true"}\sin x{/math}                                     | {math inline="true"}-\cos x + C{/math}             |
| {math inline="true"}\cos x{/math}                                     | {math inline="true"}\sin x + C{/math}              |
| {math inline="true"}\sec^2 x{/math}                                   | {math inline="true"}\tan x + C{/math}              |
| {math inline="true"}\frac{1}{\sqrt{1-x^2}}{/math}                     | {math inline="true"}\arcsin x + C{/math}           |
| {math inline="true"}\frac{1}{1+x^2}{/math}                            | {math inline="true"}\arctan x + C{/math}           |

### Integration by parts

The product rule run in reverse — reach for it when integrating a product of two functions of different types (e.g. polynomial × exponential, or polynomial × trig):

{math}\int u\,dv = uv - \int v\,du{/math}

Pick {math inline="true"}u{/math} as the part that gets *simpler* when differentiated (LIATE heuristic: Log, Inverse trig, Algebraic, Trig, Exponential — prefer earlier in that list as {math inline="true"}u{/math}).

## The Fundamental Theorem of Calculus

Ties the two halves together: differentiation and integration are inverse operations.

**Part 1** — the derivative of an integral gets back the original function:

{math}\frac{d}{dx}\int_a^x f(t)\,dt = f(x){/math}

**Part 2** — a definite integral can be evaluated from *any* antiderivative, without summing rectangles:

{math}\int_a^b f(x)\,dx = F(b) - F(a) \quad \text{where } F'(x) = f(x){/math}

This is why "find the antiderivative" is the practical route to "find the area" — Part 2 is what you actually use when computing a definite integral by hand.

## Notes

- {math inline="true"}C{/math} (the constant of integration) only applies to indefinite integrals — it cancels out in {math inline="true"}F(b) - F(a){/math} for definite ones.
- Watch domains: {math inline="true"}\ln x{/math} and {math inline="true"}\frac{1}{x}{/math} are undefined at {math inline="true"}x = 0{/math}; {math inline="true"}\arcsin{/math} needs {math inline="true"}-1 \le x \le 1{/math}.
