---
theme: default
version: 1.0
tags: [chemistry, ph, acids, bases, reference]
plugins: [com.thoughtasylum.math]
---

# The pH Scale

pH measures the concentration of hydrogen ions ({math inline="true"}\ce{H+}{/math}, more precisely hydronium {math inline="true"}\ce{H3O+}{/math}) in a solution:

{math}\text{pH} = -\log_{10}[\ce{H+}]{/math}

It's a **logarithmic** scale, so each whole-number step is a **10× change** in H⁺ concentration — pH 3 has 10 times more free H⁺ than pH 4, and 100 times more than pH 5. Runs 0 (most acidic) to 14 (most alkaline) for common aqueous solutions at 25°C, with 7 as neutral — though pH can technically go below 0 or above 14 for very concentrated solutions.

## The full range

Colour follows the universal indicator convention (see Measuring it below) — red through orange and yellow for acidic, green at neutral, blue through violet for alkaline — so potency reads at a glance the way it would on a test strip.

|                                                                                                       | pH | Classification     | Example substances                                            |
|:------------------------------------------------------------------------------------------------------|:---|:-------------------|:--------------------------------------------------------------|
| <span style="display:inline-block;width:1em;height:1em;border-radius:3px;background:#e0261c;"></span> | 0  | Extremely acidic   | Battery acid (sulfuric acid, concentrated)                    |
| <span style="display:inline-block;width:1em;height:1em;border-radius:3px;background:#e8481c;"></span> | 1  | Extremely acidic   | Dilute hydrochloric acid (0.1 M), stomach acid (gastric acid) |
| <span style="display:inline-block;width:1em;height:1em;border-radius:3px;background:#f06a1c;"></span> | 2  | Very acidic        | Lemon juice, vinegar                                          |
| <span style="display:inline-block;width:1em;height:1em;border-radius:3px;background:#f6931c;"></span> | 3  | Acidic             | Orange/grapefruit juice, cola, wine                           |
| <span style="display:inline-block;width:1em;height:1em;border-radius:3px;background:#f9bb1c;"></span> | 4  | Acidic             | Tomato juice, black coffee                                    |
| <span style="display:inline-block;width:1em;height:1em;border-radius:3px;background:#eadd1f;"></span> | 5  | Weakly acidic      | Black coffee (upper end), unpolluted rainwater                |
| <span style="display:inline-block;width:1em;height:1em;border-radius:3px;background:#c8e026;"></span> | 6  | Weakly acidic      | Milk, saliva, healthy skin (~5.5–6.5)                         |
| <span style="display:inline-block;width:1em;height:1em;border-radius:3px;background:#4caf50;"></span> | 7  | Neutral            | Pure water                                                    |
| <span style="display:inline-block;width:1em;height:1em;border-radius:3px;background:#28c2a0;"></span> | 8  | Weakly alkaline    | Seawater, human blood (~7.35–7.45)                            |
| <span style="display:inline-block;width:1em;height:1em;border-radius:3px;background:#1fb4d0;"></span> | 9  | Weakly alkaline    | Baking soda (sodium bicarbonate) solution                     |
| <span style="display:inline-block;width:1em;height:1em;border-radius:3px;background:#1f8fe0;"></span> | 10 | Alkaline           | Milk of magnesia                                              |
| <span style="display:inline-block;width:1em;height:1em;border-radius:3px;background:#2f6be0;"></span> | 11 | Alkaline           | Ammonia solution (household)                                  |
| <span style="display:inline-block;width:1em;height:1em;border-radius:3px;background:#4a4fdc;"></span> | 12 | Very alkaline      | Soapy water                                                   |
| <span style="display:inline-block;width:1em;height:1em;border-radius:3px;background:#6a3fd0;"></span> | 13 | Very alkaline      | Bleach, oven cleaner                                          |
| <span style="display:inline-block;width:1em;height:1em;border-radius:3px;background:#8b3fc0;"></span> | 14 | Extremely alkaline | Drain cleaner (concentrated sodium hydroxide)                 |

Substance pH values vary somewhat by concentration and source (e.g. lemon juice is often quoted 2–3, black coffee 4–5) — treat the table as "roughly where this sits," not a lab-certified figure for any specific product.

## Acid, base, neutral

| Term          | Definition                                                                                                                                         | pH range |
| :------------ | :------------------------------------------------------------------------------------------------------------------------------------------------- | :------- |
| Acid          | Donates {math inline="true"}\ce{H+}{/math} ions in solution (Brønsted–Lowry); {math inline="true"}[\ce{H+}] > [\ce{OH-}]{/math}                    | < 7      |
| Neutral       | Equal H⁺ and OH⁻ concentrations                                                                                                                    | = 7      |
| Base / alkali | Accepts {math inline="true"}\ce{H+}{/math} ions, or donates {math inline="true"}\ce{OH-}{/math}; {math inline="true"}[\ce{OH-}] > [\ce{H+}]{/math} | > 7      |

At 25°C, pure water self-ionises to a tiny but fixed extent, giving the identity {math inline="true"}[\ce{H+}][\ce{OH-}] = 1 \times 10^{-14}{/math} — which is exactly why pH 7 (equal concentrations of each, {math inline="true"}10^{-7}{/math} mol/L) is neutral, and why pH and "pOH" (the same idea for {math inline="true"}\ce{OH-}{/math}) always add up to 14.

## Why extreme pH matters practically

- **Corrosiveness**: very low (≲2) or very high (≳12) pH solutions react aggressively with proteins and lipids in tissue — strong acids denature proteins and cause dehydration burns, strong bases *saponify* fats and tend to penetrate deeper before pain signals it, which is why alkali burns are often worse than acid burns of similar strength.
- **Biology runs in a narrow band**: most enzymes and cell processes only work within a tight pH window — human blood is tightly regulated to 7.35–7.45, and a swing of even a few tenths outside that (acidosis/alkalosis) is medically serious. Cells simply aren't built to tolerate the swings a lab reagent bottle can.
- **Buffer solutions**: mixtures (typically a weak acid plus its conjugate base, e.g. {math inline="true"}\ce{CH3COOH}{/math}/{math inline="true"}\ce{CH3COO-}{/math}) that resist pH change when small amounts of acid or base are added. Blood plasma is buffered mainly by the carbonic acid/bicarbonate system ({math inline="true"}\ce{H2CO3 <=> H+ + HCO3-}{/math}), which is what keeps blood pH stable despite metabolic acids being produced constantly.
- **Practical effect on materials**: low pH corrodes metals and etches minerals (acid rain dissolving limestone); high pH breaks down organic material and is used deliberately in oven and drain cleaners for exactly that reason.

## Measuring it

- **Litmus paper**: quick red/blue acid-or-base check, not a precise value.
- **Universal indicator**: colour gradient roughly mapping the 0–14 range (red → orange → yellow → green → blue → violet, acidic to alkaline).
- **pH meter**: an electrode measuring the actual electrochemical potential from H⁺ activity — the accurate option, used in labs and calibrated against known buffer solutions (commonly pH 4, 7, and 10).
