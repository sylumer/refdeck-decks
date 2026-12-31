---
theme: default
version: 1.0
tags: [physics, mechanics, springs, hookes-law, reference]
plugins: [com.thoughtasylum.math]
---

# Hooke's Law

{math}F = -kx{/math}

The restoring force a spring exerts is proportional to how far it's displaced from its natural (unstretched/uncompressed) length, and points back toward that natural length — hence the minus sign.

| Symbol | Meaning                               | Typical units |
| :----- | :------------------------------------ | :------------ |
| `F`    | Restoring force exerted by the spring | newtons (N)   |
| `k`    | Spring constant (stiffness)           | N/m           |
| `x`    | Displacement from natural length      | metres (m)    |

The minus sign just says the force opposes the displacement: stretch a spring to the right and it pulls back to the left, compress it and it pushes back out. In practice, people often quote just the magnitude `F = kx` (force needed *to hold* the spring at displacement `x`) and let context sort out direction.

## Spring constant `k`

A stiffer spring has a higher `k` (more force needed for the same stretch). It's a property of the specific spring — its material, wire thickness, coil diameter, and number of coils — not a universal constant. Typical values range from under 1 N/m for a loose slinky to thousands of N/m for a heavy-duty suspension spring.

## Elastic limit — where Hooke's law breaks down

Hooke's law only holds within a spring's **elastic region** — displace it far enough (past the **elastic limit**) and:

- The force-vs-extension relationship stops being a straight line.
- Beyond the **yield point**, the material deforms *permanently* — remove the force and it doesn't spring back to its original length anymore.
- Push further still and the material can fracture entirely.

So `F = -kx` is a good linear approximation for small-to-moderate displacements of most real springs, not a law of nature that holds at any extension.

## Series vs. parallel spring combinations

| Configuration                                  | Combined spring constant                                                                          | Effect                                                                        |
| :--------------------------------------------- | :------------------------------------------------------------------------------------------------ | :---------------------------------------------------------------------------- |
| **Series** (end to end)                        | {math inline="true"}\dfrac{1}{k_{\text{total}}} = \dfrac{1}{k_1} + \dfrac{1}{k_2} + \cdots{/math} | Softer overall — same force stretches each spring, so total extension adds up |
| **Parallel** (side by side, same displacement) | {math inline="true"}k_{\text{total}} = k_1 + k_2 + \cdots{/math}                                  | Stiffer overall — each spring shares the load                                 |

Note this is the *opposite* pattern from resistors: springs in series behave like capacitors in series (reciprocals add), springs in parallel behave like capacitors in parallel (values add directly).

### Worked example

Two springs, `k₁ = 200 N/m` and `k₂ = 300 N/m`.

**In series:**

{math}\frac{1}{k_{\text{total}}} = \frac{1}{200} + \frac{1}{300} = \frac{5}{600} \implies k_{\text{total}} = 120\ \text{N/m}{/math}

**In parallel:**

{math}k_{\text{total}} = 200 + 300 = 500\ \text{N/m}{/math}

## Energy stored in a spring

{math}E = \frac{1}{2}kx^2{/math}

This is the area under the `F` vs. `x` line (a triangle, since force grows linearly with displacement) — the elastic potential energy stored, recoverable as kinetic energy if released.

**Worked example**: a spring with `k = 150 N/m` stretched `x = 0.2 m`:

{math}E = \frac{1}{2}(150)(0.2)^2 = \frac{1}{2}(150)(0.04) = 3\ \text{J}{/math}

## Quick numeric example (Hooke's law itself)

A spring with `k = 250 N/m` is stretched by `0.05 m` (5 cm). The restoring force:

{math}F = kx = (250)(0.05) = 12.5\ \text{N}{/math}
