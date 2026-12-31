---
theme: default
version: 1.0
tags: [physics, chemistry, gas-laws, boyles-law, reference]
plugins: [com.thoughtasylum.math]
---

# Boyle's Law

{math}P_1 V_1 = P_2 V_2{/math}

For a **fixed amount of gas** held at **constant temperature**, pressure and volume are inversely proportional — squeeze a gas into half the volume and its pressure doubles; let it expand to twice the volume and pressure halves.

| Symbol     | Meaning                                                      |
| :--------- | :----------------------------------------------------------- |
| `P₁`, `V₁` | Initial pressure and volume                                  |
| `P₂`, `V₂` | Pressure and volume after the change                         |
| (implicit) | Temperature `T` and amount of gas `n` are both held constant |

## Why it happens physically

Gas pressure comes from molecules colliding with the container walls. Shrink the container and the same number of molecules hit the (now smaller) walls more often per second — more collisions per unit area means higher pressure. Nothing about the molecules' speed or energy changes (that's temperature), just how often and how densely they collide with the boundary.

## Where it comes from

Boyle's law is the constant-temperature special case of the **ideal gas law**:

{math}PV = nRT{/math}

Hold `n` (moles of gas) and `T` (temperature) fixed, and `nRT` is just a constant — so `PV` must stay constant too, which is exactly `P₁V₁ = P₂V₂`.

## Worked example

A gas occupies `4.0 L` at `1.0 atm`. It's compressed at constant temperature until the pressure reaches `2.5 atm`. What's the new volume?

{math}V_2 = \frac{P_1 V_1}{P_2} = \frac{(1.0)(4.0)}{2.5} = 1.6\ \text{L}{/math}

## Where Boyle's law fits among the simple gas laws

Boyle's law is one of three simple gas laws, each holding a different variable fixed while relating the other two — together they build up to the full ideal gas law above.

| Law                  | Held constant | Relationship                                   | Formula                                                        |
| :------------------- | :------------ | :--------------------------------------------- | :------------------------------------------------------------- |
| **Boyle's law**      | Temperature   | Pressure and volume inversely proportional     | {math inline="true"}P_1V_1 = P_2V_2{/math}                     |
| **Charles's law**    | Pressure      | Volume and temperature directly proportional   | {math inline="true"}\dfrac{V_1}{T_1} = \dfrac{V_2}{T_2}{/math} |
| **Gay-Lussac's law** | Volume        | Pressure and temperature directly proportional | {math inline="true"}\dfrac{P_1}{T_1} = \dfrac{P_2}{T_2}{/math} |

A quick way to keep them straight: Boyle pairs the two variables *not* held constant that move **opposite** ways (P up, V down); Charles and Gay-Lussac each pair two variables that move **together**. Temperature in all three must be in an absolute scale (kelvin), since these are proportionality relationships, not just linear ones — using °C would break the ratios.

## Practical notes

- Boyle's law assumes an *ideal* gas — real gases deviate at very high pressure or very low temperature, where intermolecular forces and molecular volume start to matter (see the van der Waals equation for a correction).
- Common real-world example: a scuba diver's lungs and dive computer calculations rely directly on Boyle's law — air in the lungs (or in a rising bubble) expands as ambient pressure drops on ascent, which is why divers are taught never to hold their breath while surfacing.
