---
theme: default
version: 1.0
tags: [biology, cells, metabolism, reference]
plugins: [com.thoughtasylum.math]
---

# Cellular Respiration

How cells break down glucose to release usable energy (ATP). Aerobic respiration is the reverse-looking counterpart of photosynthesis.

## Overall equation

{math}\ce{C6H12O6 + 6O2 -> 6CO2 + 6H2O} + \text{energy (ATP)}{/math}

Glucose + oxygen → carbon dioxide + water + energy. This is the net result of aerobic respiration run all the way through; the actual process happens in stages, not as one reaction.

## The four stages

| Stage                                                                  | Location                                                | Rough ATP yield                                                                                   |
| :--------------------------------------------------------------------- | :------------------------------------------------------ | :------------------------------------------------------------------------------------------------ |
| 1. Glycolysis                                                          | Cytoplasm                                               | Net 2 ATP (substrate-level), + 2 NADH                                                             |
| 2. Pyruvate oxidation                                                  | Mitochondrial matrix (after pyruvate is transported in) | 0 ATP directly, + 2 NADH                                                                          |
| 3. Krebs / citric acid cycle                                           | Mitochondrial matrix                                    | 2 ATP (substrate-level), + 6 NADH + 2 {math inline="true"}\ce{FADH2}{/math}                       |
| 4. Oxidative phosphorylation (electron transport chain + chemiosmosis) | Inner mitochondrial membrane                            | Bulk of the ATP — NADH/{math inline="true"}\ce{FADH2}{/math} from stages 1–3 are "cashed in" here |

Only glycolysis happens outside the mitochondria; everything from pyruvate oxidation onward happens inside it, with the electron transport chain built into the folded inner membrane (cristae) to maximise surface area.

1. **Glycolysis** splits one glucose (6C) into two pyruvate (3C) molecules, net-producing 2 ATP and 2 NADH. Doesn't need oxygen — this is the one stage anaerobic respiration/fermentation can still run.
2. **Pyruvate oxidation** converts each pyruvate into acetyl-CoA (2C), releasing {math inline="true"}\ce{CO2}{/math} and producing NADH — the link step between glycolysis and the Krebs cycle.
3. **Krebs cycle** oxidises acetyl-CoA fully, releasing more {math inline="true"}\ce{CO2}{/math} and generating the bulk of the electron carriers (NADH, {math inline="true"}\ce{FADH2}{/math}) that feed the next stage, plus a small amount of ATP directly.
4. **Oxidative phosphorylation** uses the NADH/{math inline="true"}\ce{FADH2}{/math} collected so far to drive an electron transport chain, pumping protons across the inner mitochondrial membrane and using that gradient (chemiosmosis, via ATP synthase) to generate the large majority of the cell's ATP. This stage is where the oxygen actually gets used — as the final electron acceptor, forming water.

## Total ATP yield — why the number varies

Textbooks commonly cite **~30–32 ATP per glucose** for aerobic respiration overall (older texts often say ~36–38). There's no single "correct" figure because the yield depends on assumptions that vary by cell type and textbook:

- Which shuttle system ferries cytoplasmic NADH (from glycolysis) into the mitochondrion — the glycerol-3-phosphate shuttle costs more than the malate-aspartate shuttle
- The exact ATP-per-NADH and ATP-per-{math inline="true"}\ce{FADH2}{/math} conversion ratios assumed (commonly ~2.5 and ~1.5 respectively in modern estimates, vs. the older round numbers of 3 and 2)
- Losses to proton leak and use of the gradient for things other than ATP synthesis

Treat any single number in a textbook as an approximation, not a measured constant.

## Aerobic vs. anaerobic respiration (fermentation)

Oxidative phosphorylation depends on oxygen being available as the final electron acceptor — no oxygen, no electron transport chain, and NADH/{math inline="true"}\ce{FADH2}{/math} back up with nowhere to unload. Glycolysis can keep running without oxygen, but only if NAD+ is regenerated some other way, which is what fermentation does:

| Organism                              | Anaerobic pathway        | Product                                                  |
| :------------------------------------ | :----------------------- | :------------------------------------------------------- |
| Animals (muscle cells under exertion) | Lactic acid fermentation | Pyruvate → lactic acid (lactate)                         |
| Yeast, some plant cells               | Alcoholic fermentation   | Pyruvate → ethanol + {math inline="true"}\ce{CO2}{/math} |

Fermentation itself doesn't generate more ATP — it exists purely to regenerate NAD+ so glycolysis can continue producing its small, oxygen-independent yield of 2 ATP per glucose. That's why fermentation is a much less efficient fallback: cells resort to it when oxygen is scarce (e.g. muscle cells during intense exercise outrunning blood oxygen supply) rather than by preference.
