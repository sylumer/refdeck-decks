---
theme: default
version: 1.0
tags: [3d-printing, glossary, reference]
---

# 3D Printing / FDM Glossary

Quick lookup for FDM terms: printer types, print settings, bed adhesion, defects, supports and hardware.

## Printer types

| Term                            | Meaning                                                                                                                                                                                                                                                      |
| :------------------------------ | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| FDM (Fused Deposition Modeling) | Melts and extrudes plastic filament through a heated nozzle, layer by layer. What this glossary covers — cheapest and most common consumer 3D printing process.                                                                                              |
| Resin printer (SLA/MSLA/DLP)    | Cures liquid photopolymer resin with UV light, layer by layer, instead of extruding melted plastic. Much finer detail than FDM, but resin is messier and needs post-cure/wash steps.                                                                         |
| Bed slinger                     | An FDM printer where the print bed itself moves (typically on the Y axis) while the head moves on X/Z, or vice versa — the classic Ender-3/Prusa i3 layout. Simple and cheap, but the moving bed's mass limits print speed and can cause the part to wobble. |
| CoreXY                          | An FDM frame design where the bed stays fixed and the print head moves on both X and Y via a pair of interlinked belts. Higher achievable speeds/accelerations than a bed slinger since no heavy bed is being thrown around.                                 |

## Print settings

| Term                             | Meaning                                                                                                                                                                     |
| :------------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Layer height                     | Thickness of each printed layer (mm). Smaller = finer detail, slower print; typical range 0.1–0.3mm for a 0.4mm nozzle.                                                     |
| Nozzle diameter                  | Hole diameter the plastic extrudes through (commonly 0.4mm). Larger = faster prints, coarser detail; smaller = fine detail, slower.                                         |
| Infill                           | The internal fill structure of a part, between the solid outer walls (not a solid block).                                                                                   |
| Infill percentage                | How dense that internal fill is, 0–100%. 15–20% is typical for general parts; higher for load-bearing ones.                                                                 |
| Infill pattern                   | Shape of the infill lattice — grid (fast, simple, good general use), honeycomb (strong, slower), gyroid (strong in all directions, fast, popular default).                  |
| Extrusion multiplier / flow rate | Scaling factor on how much filament the printer pushes out relative to nominal. Tuned to fix over/under-extrusion (rough surfaces, gaps between walls).                     |
| Print speed                      | How fast the nozzle moves while extruding (mm/s). Faster risks poor layer adhesion, ringing, and under-extrusion; slower generally improves quality.                        |
| Cooling fan                      | Fan blowing on the freshly printed layer. Helps overhangs/bridging and small detail hold shape; too much cooling on some materials (ABS, nylon) causes warping/weak layers. |

## Bed and adhesion

| Term                 | Meaning                                                                                                                                                                                               |
|:---------------------|:------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Bed levelling        | Ensuring the nozzle is the same distance from the bed across its whole surface, so the first layer is consistent everywhere.                                                                          |
| Z-offset             | Fine adjustment of the nozzle's height above the bed at the start of a print — too low squishes/scrapes, too high causes poor first-layer adhesion.                                                   |
| First-layer adhesion | How well the first layer sticks to the bed — the single biggest predictor of print success.                                                                                                           |
| Brim                 | Extra flat perimeter lines printed around a part's base, attached to it, to increase bed contact area. Removed after printing.                                                                        |
| Skirt                | Perimeter lines printed *around but not touching* the part, purely to prime the nozzle and check flow before the real print starts.                                                                   |
| Raft                 | A full sacrificial base layer printed under the part, then removed — used for tricky adhesion or uneven beds.                                                                                         |
| Adhesion methods     | Glue stick (cheap, easy, works on glass/PEI), hairspray (older method, messy), PEI sheet (textured or smooth build surface, generally excellent grip), painter's tape (cheap, good for PLA on glass). |

## Common defects

| Term            | Meaning                                                                                                                                                                                                         |
| :-------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Stringing       | Thin wisps of plastic left between separate features, from filament oozing during travel moves. Fixed with retraction tuning, temperature, and travel speed.                                                    |
| Warping         | Corners/edges of a print lifting or curling away from the bed as it cools unevenly. Worse on high-shrinkage materials (ABS, nylon); combated with heated beds, enclosures, brims.                               |
| Elephant's foot | The bottom layers of a print bulging outward slightly because they're squished under the weight of the rest of the part while still soft. Fixed with a small Z-offset/first-layer horizontal expansion setting. |

## Overhangs, bridging, and supports

| Term                         | Meaning                                                                                                                                                         |
| :--------------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Overhangs                    | Sections of a model that extend outward with nothing directly beneath them. Anything much past 45° from vertical typically needs support.                       |
| Bridging                     | Printing a horizontal span between two supported points with nothing underneath, relying on tension/cooling rather than support material.                       |
| Supports                     | Sacrificial structures the slicer generates to hold up overhangs/bridges, removed after printing.                                                               |
| Support type — normal (grid) | Support built as a straight vertical lattice under the overhang. Simple, strong, but more material and harder to remove/leaves more surface marking.            |
| Support type — tree          | Branching supports that grow from a few bed contact points up to just the specific spots that need holding. Less material, easier removal, but pickier to tune. |

## Hardware and workflow

| Term                  | Meaning                                                                                                                                                                                                                                       |
| :-------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Slicer                | Software that converts a 3D model into printer instructions (G-code) — sets layer height, infill, supports, speed, temperatures, etc.                                                                                                         |
| G-code                | The plain-text instruction language printers actually run — line-by-line moves, extrusion amounts, temperatures. What the slicer outputs.                                                                                                     |
| Filament diameter     | The filament's own thickness — 1.75mm is the near-universal standard on hobby printers; 2.85mm (sometimes marketed as "3mm") is used by some industrial and older printers. Not interchangeable without hardware changes.                     |
| Direct drive extruder | The extruder motor sits right at the hotend, pushing filament a short distance before it melts. Better for flexible filaments (TPU) and precise retraction, at the cost of more mass moving on the print head.                                |
| Bowden extruder       | The extruder motor is mounted off the print head (on the frame), pushing filament through a long tube to a remote hotend. Lighter, faster-moving head, but retraction and flexible-filament handling are worse due to tube slack/compression. |
| Retraction            | Pulling filament backward slightly before a travel move, to relieve pressure and reduce ooze/stringing. Tuned by distance (mm) and speed.                                                                                                     |
