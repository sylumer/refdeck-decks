---
theme: default
version: 1.0
tags: [chemistry, bonds, ionic, covalent, metallic, reference]
plugins: [com.thoughtasylum.math]
---

# Chemical Bonds

The three true bond types — ionic, covalent, metallic — plus the weaker intermolecular forces that get confused with them. All arise from atoms rearranging electrons to reach a lower-energy, more stable configuration.

## Comparison at a glance

| Bond type                       | Mechanism                                  | Typical strength                         | Example                | Key property                                                 |
|:--------------------------------|:-------------------------------------------|:-----------------------------------------|:-----------------------|:-------------------------------------------------------------|
| Ionic                           | Electron transfer                          | Strong (~400–4000 kJ/mol lattice energy) | NaCl                   | Hard, brittle crystals; conducts molten/dissolved, not solid |
| Covalent                        | Electron sharing                           | Strong (~150–1000 kJ/mol)                | H₂O, diamond (C)       | Directional; molecular or network solids                     |
| Metallic                        | Delocalised electron "sea"                 | Variable (~75–1000+ kJ/mol)              | Cu, Fe                 | Conducts electricity/heat, malleable, ductile                |
| *(not a bond — intermolecular)* | Weak residual attraction between molecules | Weak (~0.5–40 kJ/mol)                    | Water's hydrogen bonds | Holds molecules together, not atoms within them              |

## Ionic bonds

Formed by **transferring** one or more electrons from a metal (low electronegativity, loses electrons easily) to a nonmetal (high electronegativity, gains them readily) — both atoms end up with a full outer shell, and the resulting opposite charges attract electrostatically.

**Example — NaCl**: sodium (1 valence electron) gives its electron to chlorine (7 valence electrons, needs 1 more), producing {math inline="true"}\ce{Na+}{/math} and {math inline="true"}\ce{Cl-}{/math}. Rather than discrete molecules, the ions pack into a repeating **crystal lattice** where each ion is surrounded by ions of the opposite charge — this is why ionic compounds form hard, high-melting-point crystalline solids that shatter (rather than bend) under stress: displacing one layer lines up same-charge ions and they repel.

Ionic solids don't conduct electricity, but molten or dissolved (in water) they do — the ions become free to move and carry charge.

## Covalent bonds

Formed by **sharing** electron pairs between atoms, typically between two nonmetals. How many pairs are shared sets the bond order:

| Type   | Shared pairs | Example                     | Relative strength/length |
| :----- | :----------- | :-------------------------- | :----------------------- |
| Single | 1            | C–C (ethane)                | Weakest, longest         |
| Double | 2            | C=C (ethene)                | Stronger, shorter        |
| Triple | 3            | C≡C (ethyne/acetylene), N≡N | Strongest, shortest      |

**Polar vs. nonpolar covalent** — depends on the **electronegativity difference** ({math inline="true"}\Delta\chi{/math}) between the bonded atoms, which determines how evenly the shared electrons are distributed:

| {math inline="true"}\Delta\chi{/math} | Bond character    | Example           |
| :------------------------------------ | :---------------- | :---------------- |
| 0–0.4                                 | Nonpolar covalent | C–H, Cl–Cl        |
| 0.4–1.7                               | Polar covalent    | H–O (water), H–Cl |
| > 1.7                                 | Considered ionic  | Na–Cl             |

These thresholds (commonly attributed to Linus Pauling's scale) are a convenient rule of thumb, not a hard physical boundary — real bonding character shifts smoothly along a spectrum from purely covalent to purely ionic rather than switching at an exact cutoff.

## Metallic bonding

Metal atoms release their outer (valence) electrons into a shared, delocalised "sea" that flows freely around a lattice of positively charged metal ions. No electron belongs to any one atom.

This single picture explains several otherwise-unrelated metal properties:

- **Electrical/thermal conductivity** — the mobile electron sea carries charge and heat readily, with no bonds to break.
- **Malleability and ductility** — because bonding isn't directional (unlike covalent bonds), metal ion layers can slide past each other under stress without breaking the metallic bond; the electron sea simply reflows around them. This is why metals can be hammered into sheets or drawn into wires, while ionic crystals shatter under the same stress.
- **Lustre** — the free electrons readily absorb and re-emit light at most visible wavelengths, giving metals their reflective sheen.

## Not bonds: intermolecular forces

These act **between** separate molecules (holding a substance together in bulk), not between the atoms **within** one molecule — much weaker than any of the three bonds above, but still responsible for a lot of everyday physical behaviour (boiling points, solubility, why water beads up).

| Force                             | Cause                                                                                                                  | Typical strength                             | Example                                                   |
| :-------------------------------- | :--------------------------------------------------------------------------------------------------------------------- | :------------------------------------------- | :-------------------------------------------------------- |
| Hydrogen bonding                  | Strong dipole attraction where H is bonded to a small, highly electronegative atom (N, O, F)                           | ~10–40 kJ/mol                                | Water's high boiling point vs. H₂S                        |
| Dipole-dipole                     | Attraction between permanent partial charges on polar molecules                                                        | ~5–25 kJ/mol                                 | HCl molecules aligning +/−                                |
| Van der Waals / London dispersion | Temporary, fluctuating electron distributions inducing brief dipoles — present in *every* molecule, even nonpolar ones | ~0.5–5 kJ/mol (increases with molecule size) | Why nonpolar N₂ or noble gases liquefy at all when cooled |

**These are not chemical bonds** in the ionic/covalent/metallic sense — no electrons are transferred or shared between molecules, and breaking them (e.g. boiling water) doesn't break any molecule apart, it only separates molecules that were already intact. Confusing "hydrogen bond" (an intermolecular attraction) with a covalent O–H bond (an intramolecular bond) is one of the most common mix-ups in introductory chemistry.
