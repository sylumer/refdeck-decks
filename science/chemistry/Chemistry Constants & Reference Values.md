---
theme: default
version: 1.0
tags: [chemistry, constants, reference, stp]
plugins: [com.thoughtasylum.math, com.thoughtasylum.copy]
---

# Chemistry Constants & Reference Values

Chemistry-specific constants and reference conditions, with copyable values. STP has two common definitions in circulation — both are given below since mixing them up is a classic source of "why doesn't my molar volume match the textbook" confusion.

| Symbol / term                  | Value                                      |              Copy              | Used for                                                     |
|:-------------------------------|:-------------------------------------------|:------------------------------:|:-------------------------------------------------------------|
| `N_A` — Avogadro's number      | `6.02214076e23 /mol` (exact)               |   {copy}6.02214076e23{/copy}   | Number of particles in one mole                              |
| `R` — gas constant             | `8.314462618 J mol^-1 K^-1`                |    {copy}8.314462618{/copy}    | Ideal gas law `PV=nRT`, SI/energy calculations               |
| `R` — gas constant (atm units) | `0.0820574 L*atm mol^-1 K^-1`              |     {copy}0.0820574{/copy}     | Ideal gas law when working in litres and atmospheres         |
| `F` — Faraday constant         | `96485.33212 C/mol`                        |    {copy}96485.33212{/copy}    | Charge per mole of electrons; electrolysis, electrochemistry |
| `u` — atomic mass unit         | `1.66053906892e-27 kg` (`≈ 1 g/mol / N_A`) | {copy}1.66053906892e-27{/copy} | Defines atomic/molecular weights on the periodic table       |
| `atm` — standard atmosphere    | `101325 Pa` (exact, `= 1.01325 bar`)       |      {copy}101325{/copy}       | Standard reference pressure                                  |
| pH neutral point               | `pH 7` (at 25°C)                           |               -                | Where `[H+] = [OH-] = 1e-7 mol/L`                            |
| Water specific heat capacity   | `4.184 J g^-1 °C^-1` (at 25°C)             |       {copy}4.184{/copy}       | Calorimetry; defines the (historical) calorie                |
| Water density (4°C)            | `0.999972 g/mL` (≈ maximum density)        |     {copy}0.999972{/copy}      | Reference point — water is *denser* at 4°C than at 0°C ice   |
| Water density (25°C)           | `0.997047 g/mL`                            |     {copy}0.997047{/copy}      | Common lab/room-temperature reference                        |
| Water density (100°C)          | `0.958 g/mL`                               |       {copy}0.958{/copy}       | Near boiling                                                 |

## STP — two definitions, don't mix them up

| Definition                                                                            | Temperature         | Pressure              | Molar volume of ideal gas | Copy                |
| :------------------------------------------------------------------------------------ | :------------------ | :-------------------- | :------------------------ | :------------------ |
| **Old / traditional STP** (still common in general chemistry courses and older texts) | `0°C` (`273.15 K`)  | `1 atm` (`101325 Pa`) | `22.414 L/mol`            | {copy}22.414{/copy} |
| **Current IUPAC STP** (since 1982)                                                    | `0°C` (`273.15 K`)  | `1 bar` (`100000 Pa`) | `22.711 L/mol`            | {copy}22.711{/copy} |
| **NTP** (a separate, distinct convention — not STP at all)                            | `20°C` (`293.15 K`) | `1 atm`               | `24.055 L/mol`            | {copy}24.055{/copy} |

The difference between the two STP definitions comes purely from `1 atm` vs. `1 bar` — a small (~1.3%) pressure difference that shifts the "nice round number" molar volume most people memorise from `22.4 L/mol` to `22.7 L/mol`. Always check which convention a source or exam is using; `22.4 L/mol` is still the far more commonly *taught* figure even though IUPAC moved on decades ago.

## Worked example: molar volume check

Using the ideal gas law at old STP (0°C, 1 atm) for 1 mole:

{math}V = \frac{nRT}{P} = \frac{(1)(0.0820574)(273.15)}{1} = 22.414\ \text{L}{/math}

matching the table above.

## Notes

- `R`, `N_A`, and `F` are all tied together: `F = N_A * e` (Avogadro's number times the elementary charge), which is why Faraday's constant shows up whenever you're converting between moles of electrons and coulombs of charge in electrolysis calculations.
- Water's density peak at 4°C (rather than at freezing) is why ice floats and why lakes freeze top-down instead of bottom-up — denser 4°C water sinks below the colder water near the surface.
- The historical "calorie" (small cal) was originally *defined* as the energy needed to raise 1 g of water by 1°C, which is why water's specific heat capacity is almost exactly `1 cal/(g·°C)`, with `1 cal = 4.184 J`.
