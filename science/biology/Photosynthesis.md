---
theme: default
version: 1.0
tags: [biology, cells, plants, reference]
plugins: [com.thoughtasylum.math]
---

# Photosynthesis

How plants (and algae, cyanobacteria) turn light energy into chemical energy, building glucose from {math inline="true"}\ce{CO2}{/math} and water and releasing {math inline="true"}\ce{O2}{/math} as a byproduct.

## Overall equation

{math}\ce{6CO2 + 6H2O ->[light energy] C6H12O6 + 6O2}{/math}

Carbon dioxide + water + light → glucose + oxygen. It's the reverse-looking counterpart of cellular respiration, which burns glucose back down to {math inline="true"}\ce{CO2}{/math} and water to release energy.

## Where it happens

All of it takes place inside chloroplasts, in cells that contain them (leaf mesophyll cells, mainly):

| Structure          | Role                                                                                                                           |
| :----------------- | :----------------------------------------------------------------------------------------------------------------------------- |
| Thylakoid membrane | Stacks of membrane discs (grana) holding chlorophyll and the photosystems — this is where the light-dependent reactions happen |
| Stroma             | Fluid-filled space around the thylakoids — this is where the Calvin cycle (light-independent reactions) happens                |

## The two stages

Photosynthesis isn't one reaction — it's two linked stages, and the first stage's outputs are the second stage's inputs.

### 1. Light-dependent reactions (thylakoid membrane)

- **Inputs:** light, water, ADP + Pi, NADP+
- **Outputs:** ATP, NADPH, {math inline="true"}\ce{O2}{/math} (byproduct)
- Chlorophyll absorbs light energy and uses it to split water molecules (photolysis) — this is where the {math inline="true"}\ce{O2}{/math} humans and animals breathe actually comes from. The energy drives an electron transport chain that pumps out ATP and loads up NADPH, both of which get handed off to the Calvin cycle.

### 2. Calvin cycle / light-independent reactions (stroma)

- **Inputs:** {math inline="true"}\ce{CO2}{/math}, ATP and NADPH (from stage 1)
- **Outputs:** glucose (built up over multiple turns of the cycle), ADP + Pi and NADP+ (returned to stage 1 to be recharged)
- Despite the older name "dark reactions," this stage doesn't need darkness — it just doesn't need light *directly*. It does need a steady supply of ATP/NADPH from the light-dependent reactions, so in practice it stops soon after the light does. {math inline="true"}\ce{CO2}{/math} is fixed onto an existing 5-carbon molecule (RuBP) via the enzyme RuBisCO, then run through a series of reduction steps to eventually build glucose.

## Factors affecting rate

Three environmental factors matter, and — importantly — whichever one is scarcest at any given moment is the **limiting factor**, capping the rate regardless of how favourable the other two are:

| Factor                                            | Effect                                                                                                                       |
| :------------------------------------------------ | :--------------------------------------------------------------------------------------------------------------------------- |
| Light intensity                                   | Rate rises with intensity until another factor caps it, then plateaus                                                        |
| {math inline="true"}\ce{CO2}{/math} concentration | Rate rises with concentration until another factor caps it, then plateaus                                                    |
| Temperature                                       | Rate rises with temperature (faster enzyme activity) up to an optimum, then falls sharply as enzymes (e.g. RuBisCO) denature |

A classic exam framing: on a rate-vs-light graph, a flat plateau at high light means something *else* ({math inline="true"}\ce{CO2}{/math} or temperature) has become the limiting factor — increasing light further won't help until that other factor is addressed.

## Why it matters

- **Base of most food chains** — photosynthesis is the primary producer step nearly every ecosystem's energy ultimately traces back to; almost all other organisms either eat plants or eat something that ate plants.
- **Source of atmospheric oxygen** — the {math inline="true"}\ce{O2}{/math} released as a byproduct of the light-dependent reactions is what built up Earth's oxygen-rich atmosphere over geological time, and what aerobic respiration (including ours) depends on.
- **Carbon fixation** — it's the main route by which inorganic atmospheric {math inline="true"}\ce{CO2}{/math} gets converted into organic molecules, making it central to the global carbon cycle.
