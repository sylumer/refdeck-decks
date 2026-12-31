---
theme: default
version: 1.0
tags: [electronics, wire, awg, cable, reference]
plugins: [com.thoughtasylum.math]
---

# AWG Wire Gauge Reference

- American Wire Gauge (AWG): the lower the number, the thicker the wire.
- Diameter roughly doubles every 6 gauges.
- Cross-sectional area roughly doubles every 3 gauges. Current-carrying capacity rises with it, but more slowly.

## Gauge to diameter and area

Diameter follows {math inline="true"}d_n = 0.005 \times 92^{(36-n)/39}{/math} inches for gauge {math inline="true"}n{/math} — not needed day-to-day, but it's why the table below isn't a rounding-friendly sequence.

|        AWG | Diameter (mm) | Diameter (in) | Area (mm²) | Ampacity, building wire (A) | Ampacity, free air (A) | Ampacity, chassis wiring (A) |
|-----------:|--------------:|--------------:|-----------:|----------------------------:|-----------------------:|-----------------------------:|
| 0000 (4/0) |         11.68 |         0.460 |      107.2 |                         260 |                    405 |                          380 |
|  000 (3/0) |         10.40 |         0.410 |       85.0 |                         225 |                    350 |                          328 |
|   00 (2/0) |          9.27 |         0.365 |       67.4 |                         195 |                    300 |                          283 |
|    0 (1/0) |          8.25 |         0.325 |       53.5 |                         170 |                    260 |                          245 |
|          2 |          6.54 |         0.258 |       33.6 |                         130 |                    190 |                          181 |
|          4 |          5.19 |         0.204 |       21.2 |                          95 |                    140 |                          135 |
|          6 |          4.11 |         0.162 |       13.3 |                          75 |                    105 |                          101 |
|          8 |          3.26 |         0.128 |       8.37 |                          55 |                     80 |                           73 |
|         10 |          2.59 |         0.102 |       5.26 |                          40 |                     55 |                           55 |
|         12 |          2.05 |         0.081 |       3.31 |                          30 |                     40 |                           41 |
|         14 |          1.63 |         0.064 |       2.08 |                          25 |                     35 |                           32 |
|         16 |          1.29 |         0.051 |       1.31 |                          18 |                     24 |                           22 |
|         18 |          1.02 |         0.040 |      0.823 |                          14 |                     18 |                           16 |
|         20 |         0.812 |         0.032 |      0.518 |                           — |                      — |                           11 |
|         22 |         0.644 |         0.025 |      0.326 |                           — |                      — |                            7 |
|         24 |         0.511 |         0.020 |      0.205 |                           — |                      — |                          3.5 |
|         26 |         0.405 |         0.016 |      0.129 |                           — |                      — |                          2.2 |
|         28 |         0.321 |         0.013 |      0.081 |                           — |                      — |                          1.4 |
|         30 |         0.255 |         0.010 |     0.0509 |                           — |                      — |                         0.86 |

All three ampacity columns are for copper. Building wire is NEC 2023 Table 310.16: no more than three current-carrying conductors in raceway, cable or earth. Free air is NEC 2023 Table 310.17: a single insulated conductor in free air. Both use the 90°C insulation rating at 30°C ambient. Chassis wiring is a common rule of thumb (as published by PowerStream) for unbundled wire in open air inside equipment, not a code figure.

The NEC figures are not breaker sizes. Overcurrent protection is normally limited to 15 A for 14 AWG, 20 A for 12 AWG and 30 A for 10 AWG (7 A for 18 AWG and 10 A for 16 AWG), and the lower temperature rating of a terminal can cap the usable current. Derate for bundled conductors and higher ambient temperatures, and follow the applicable electrical code for anything mains-connected.

## Relative thickness

<div class="refdeck-awg-scale">
  <svg viewBox="0 0 620 120" xmlns="http://www.w3.org/2000/svg">
    <line x1="10" y1="70" x2="610" y2="70" stroke="currentColor" stroke-opacity="0.3"/>
    <circle cx="60" cy="70" r="40.00" fill="currentColor"/>
    <text x="60" y="23" font-size="11" text-anchor="middle" fill="currentColor">0000</text>
    <circle cx="180" cy="70" r="17.77" fill="currentColor"/>
    <text x="180" y="45" font-size="11" text-anchor="middle" fill="currentColor">4</text>
    <circle cx="290" cy="70" r="8.86" fill="currentColor"/>
    <text x="290" y="54" font-size="11" text-anchor="middle" fill="currentColor">10</text>
    <circle cx="390" cy="70" r="5.57" fill="currentColor"/>
    <text x="390" y="57" font-size="11" text-anchor="middle" fill="currentColor">14</text>
    <circle cx="480" cy="70" r="3.50" fill="currentColor"/>
    <text x="480" y="59" font-size="11" text-anchor="middle" fill="currentColor">18</text>
    <circle cx="565" cy="70" r="1.75" fill="currentColor"/>
    <text x="565" y="61" font-size="11" text-anchor="middle" fill="currentColor">24</text>
  </svg>
</div>

<style>
.refdeck-awg-scale svg { width: 100%; max-width: 560px; height: auto; }
</style>

## Common gauges for common uses

| Use                               | Typical AWG  | Why                                                   |
| :-------------------------------- | :----------- | :---------------------------------------------------- |
| USB / phone charging cables       | 24–28        | Low current, flexibility matters more than resistance |
| Breadboard jumper wires           | 22           | Standard 0.1" header pitch fit                        |
| Household lamp cord               | 18           | Fine for a few amps over short runs                   |
| Household branch circuit (15 A)   | 14           | US NEC minimum for a 15 A circuit                     |
| Household branch circuit (20 A)   | 12           | US NEC minimum for a 20 A circuit                     |
| Car audio power (moderate amp)    | 8–10         | Short high-current run to a car battery               |
| Car battery jumper cables         | 4–6          | Very high transient current                           |
| Service entrance / sub-panel feed | 2 and larger | Whole-building current                                |

## Solid vs. stranded

Solid core holds a bend and crimps predictably (good for breadboards, wall wiring); stranded flexes without fatigue-cracking (good for anything that moves — cables, robotics, vehicles). A stranded wire's AWG rating is by total conductor cross-section, not the gauge of each strand.

## Skin effect note

At mains frequencies (50/60 Hz) skin effect is negligible for AWG-scale conductors — DC ampacity tables apply. It only matters at radio frequencies or with very large conductors, where current crowds toward the surface and effective resistance rises.
