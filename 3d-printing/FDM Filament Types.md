---
theme: default
version: 1.0
tags: [3d-printing, filament, materials, reference]
---

# FDM Filament Types

Practical comparison of common FDM filaments — what to feed the printer, and why.

## Comparison table

| Filament              | Nozzle temp                        | Bed temp                | Enclosure needed?      | Heated bed needed? | Strength / flex                                      | UV / outdoor                | Difficulty   | Typical uses                                       |
|:----------------------|:-----------------------------------|:------------------------|:-----------------------|:-------------------|:-----------------------------------------------------|:----------------------------|:-------------|:---------------------------------------------------|
| PLA                   | 190–220°C                          | 0–60°C (often unheated) | No                     | No                 | Rigid, brittle-ish, low heat resistance              | Poor — degrades in sun      | Beginner     | Prototypes, décor, low-stress parts                |
| PLA+                  | 200–225°C                          | 0–60°C                  | No                     | No                 | Tougher, less brittle than PLA                       | Poor                        | Beginner     | Same as PLA where a bit more toughness helps       |
| ABS                   | 230–250°C                          | 90–110°C                | Recommended            | Yes                | Tough, impact-resistant, decent heat resistance      | Fair–good                   | Advanced     | Functional parts, automotive, enclosures           |
| PETG                  | 230–250°C                          | 70–90°C                 | Optional               | Yes                | Tough, flexible-ish, good layer adhesion             | Good                        | Intermediate | Mechanical parts, outdoor brackets, containers     |
| TPU (flexible)        | 210–230°C                          | 0–60°C                  | No                     | Optional           | Elastic, very durable, abrasion-resistant            | Fair–good (grade-dependent) | Advanced     | Phone cases, gaskets, wearables, tyres             |
| Nylon                 | 240–270°C                          | 70–100°C                | Recommended            | Yes                | Very tough, flexible, high wear resistance           | Fair (yellows over time)    | Advanced     | Gears, hinges, load-bearing mechanical parts       |
| ASA                   | 230–260°C                          | 90–110°C                | Recommended            | Yes                | Tough, similar to ABS                                | Excellent                   | Advanced     | Outdoor enclosures, automotive, signage            |
| PC (polycarbonate)    | 260–310°C                          | 100–120°C               | Required               | Yes                | Very rigid, high impact/heat resistance              | Fair                        | Advanced     | High-strength functional parts, heat-exposed parts |
| Wood-fill (composite) | 190–220°C                          | 0–60°C                  | No                     | No                 | Rigid, brittle, sandable/stainable                   | Poor                        | Intermediate | Decorative, models with a wood look/finish         |
| Carbon-fibre-filled   | 220–260°C (base-plastic dependent) | Base-plastic dependent  | Base-plastic dependent | Usually yes        | Stiff, high strength-to-weight, abrasive to hardware | Base-plastic dependent      | Advanced     | Rigid structural parts, drone frames, tooling      |

## Notes and gotchas

**PLA / PLA+** — easiest material there is: low temps, no bed heat strictly required, minimal warping, barely any smell. Downside is low heat resistance (softens well under 60°C, so no hot-car dashboards or dishwashers) and it embrittles/discolours outdoors within months.

**ABS** — warps badly on anything but a heated bed in a draft-free enclosure; corners lift if the room is cold. Emits distinct fumes while printing (styrene) — print in a ventilated space, not a bedroom. Rewards ABS-slurry or brim for bed adhesion.

**PETG** — the "PLA replacement for stronger parts" pick. Prone to stringing (thin wisps between travel moves) — dial in retraction and cooling. Sticks *too* well to some bed surfaces (PEI can weld to it); a release agent or different sheet may be needed. Slight ooze compared to PLA.

**TPU** — the flexibility that makes it useful also makes it hard to print: it buckles in a Bowden extruder's push tube, so direct-drive is strongly preferred. Print slow (much slower than rigid filaments) and with minimal retraction, or it jams.

**Nylon** — highly hygroscopic: pulls moisture from the air within hours of opening, and wet nylon prints bubble, pop, and lose strength. Store in a sealed container with desiccant, and dry (in a filament dryer or oven at ~70°C) before printing if it's been exposed. Poor bed adhesion — needs specific adhesives (glue stick, nylon-specific bed treatments) or a garolite/PA bed surface.

**ASA** — chemically similar to ABS but UV-stable, so treat it as "ABS but for parts that live outside." Same enclosure/ventilation needs as ABS.

**PC** — highest temps on this list, on both nozzle and bed; needs an all-metal hotend and genuinely enclosed chamber to avoid warping and layer delamination. Also hygroscopic — dry before use.

**Wood-fill / composite** — wood-fill is PLA-based with wood particulate mixed in: prints like PLA but is more abrasive on brass nozzles (hardened nozzle recommended for long-term use) and can clog fine nozzles if particles clump. Carbon-fibre-filled filaments are typically a PLA, PETG, or nylon base reinforced with chopped CF — inherits the base plastic's temperature/bed needs, but the CF is highly abrasive, so a hardened steel or ruby nozzle is close to mandatory, and it wears out anything softer within a spool or two.
