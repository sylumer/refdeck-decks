---
theme: default
version: 1.0
tags: [physics, constants, reference, formulas]
plugins: [com.thoughtasylum.math, com.thoughtasylum.copy]
---

# Physical Constants

Values are [CODATA](https://codata.org)-recommended, and rounded to a value suitable for most reference calculations. Measured values are from the 2022 CODATA adjustment.

| Symbol | Name                               | Value                             | Copy                           | Used for                                                             |
| :----- | :--------------------------------- | :-------------------------------- | :----------------------------- | :------------------------------------------------------------------- |
| `c`    | Speed of light in vacuum           | `299792458 m/s` (exact)           | {copy}299792458{/copy}         | Relativity, `E=mc²`, defines the metre                               |
| `G`    | Gravitational constant             | `6.6743e-11 m^3 kg^-1 s^-2`       | {copy}6.6743e-11{/copy}        | Newton's law of gravitation, orbital mechanics                       |
| `h`    | Planck's constant                  | `6.62607015e-34 J*s` (exact)      | {copy}6.62607015e-34{/copy}    | Photon energy `E=hf`, quantum scale                                  |
| `ħ`    | Reduced Planck's constant (`h/2π`) | `1.054571817e-34 J*s`             | {copy}1.054571817e-34{/copy}   | Quantum mechanics (Schrödinger equation, angular momentum)           |
| `e`    | Elementary charge                  | `1.602176634e-19 C` (exact)       | {copy}1.602176634e-19{/copy}   | Charge of a proton/electron, electrochemistry, semiconductor physics |
| `m_e`  | Electron mass                      | `9.1093837139e-31 kg`             | {copy}9.1093837139e-31{/copy}  | Atomic physics, particle physics                                     |
| `m_p`  | Proton mass                        | `1.67262192595e-27 kg`            | {copy}1.67262192595e-27{/copy} | Nuclear physics, roughly 1836× the electron mass                     |
| `m_n`  | Neutron mass                       | `1.67492750056e-27 kg`            | {copy}1.67492750056e-27{/copy} | Nuclear physics, slightly heavier than the proton                    |
| `N_A`  | Avogadro's number                  | `6.02214076e23 /mol` (exact)      | {copy}6.02214076e23{/copy}     | Converts between atoms/molecules and moles                           |
| `k_B`  | Boltzmann constant                 | `1.380649e-23 J/K` (exact)        | {copy}1.380649e-23{/copy}      | Links temperature to particle kinetic energy                         |
| `R`    | Ideal gas constant (`= N_A * k_B`) | `8.314462618 J mol^-1 K^-1`       | {copy}8.314462618{/copy}       | Ideal gas law `PV=nRT`                                               |
| `ε₀`   | Permittivity of free space         | `8.8541878188e-12 F/m`            | {copy}8.8541878188e-12{/copy}  | Coulomb's law, capacitance, electric fields                          |
| `μ₀`   | Permeability of free space         | `1.25663706127e-6 N/A^2`          | {copy}1.25663706127e-6{/copy}  | Magnetic fields, defines relationship with `ε₀` and `c`              |
| `g`    | Standard gravity                   | `9.80665 m/s^2` (exact, standard) | {copy}9.80665{/copy}           | Weight near Earth's surface (varies ~9.76–9.83 by location)          |

## Quick relationships worth remembering

{math}c = \frac{1}{\sqrt{\varepsilon_0 \mu_0}}{/math}

The speed of light falls straight out of the electric and magnetic constants of free space — one of the results that convinced 19th-century physicists light itself was an electromagnetic wave.

{math}R = N_A k_B{/math}

The gas constant is just Avogadro's number times Boltzmann's constant — the same physics (average kinetic energy per particle) scaled from a single particle (`k_B`) up to a mole of them (`R`).

## Notes
- `c`, `h`, `e`, `N_A`, and `k_B` are all *exact* by definition since the 2019 SI redefinition — the metre, kilogram, ampere, mole, and kelvin are now defined in terms of these constants rather than the other way around.
- `G` is the least precisely measured fundamental constant — different experiments disagree in the 4th–5th significant figure, unlike the others above which are known far more precisely.
- Standard gravity `g = 9.80665 m/s²` is a defined reference value, not a measurement — actual local gravitational acceleration varies with latitude, altitude, and local geology.
