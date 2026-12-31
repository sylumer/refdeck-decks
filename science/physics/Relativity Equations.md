---
theme: default
version: 1.0
tags: [physics, relativity, special-relativity, general-relativity, reference]
plugins: [com.thoughtasylum.math]
---

# Relativity Equations

Key special-relativity equations (all in terms of `v`, an object's speed, and `c`, the speed of light, `299792458 m/s`) plus one general-relativity result. All of these reduce to ordinary Newtonian mechanics when `v` is small compared to `c` — explaining *why* everyday life doesn't exactly feel relativistic.

## Lorentz factor — the number behind everything else here

{math}\gamma = \frac{1}{\sqrt{1 - v^2/c^2}}{/math}

**What it means**: how much time dilation, length contraction, and relativistic mass/momentum all scale by, as a function of speed. `γ = 1` at rest, and climbs slowly at first, then explodes toward infinity as `v → c`.

**When it matters**: negligible below about 10% of `c` (`γ ≈ 1.005` at `0.1c` — a 0.5% effect, usually smaller than measurement error in everyday contexts). It becomes significant above ~50% of `c` (`γ ≈ 1.15`) and dominates as `v` approaches `c` (`γ = 7.09` at `0.99c`). GPS satellites, at roughly `3.87 km/s`, sit at `γ ≈ 1 + 8×10⁻¹¹` — utterly negligible for `γ` itself, yet still large enough that ignoring *both* this and the general-relativistic gravitational time shift would drift GPS position fixes by kilometres per day.

## Time dilation

{math}\Delta t = \gamma \, \Delta t_0{/math}

**What it means**: a clock moving relative to you (or sitting deeper in a gravity well, in the GR version) ticks slower as *you* measure it. `Δt₀` is the "proper time" measured by the moving clock itself; `Δt` is the longer interval a stationary observer measures for the same two events.

**When it matters**: same threshold as `γ` above — negligible under ~10% of `c`. Directly verified by comparing atomic clocks flown on aircraft against ones left on the ground, and by muons created in the upper atmosphere surviving long enough (from Earth's frame) to reach the surface, which their ~2.2 μs rest-frame lifetime alone wouldn't allow.

## Length contraction

{math}L = \frac{L_0}{\gamma}{/math}

**What it means**: an object moving relative to you is measured as *shorter* along its direction of motion than its "proper length" `L₀` (its length in its own rest frame). Perpendicular dimensions are unaffected.

**When it matters**: same `γ` threshold — irrelevant for cars and planes, real for particle accelerator physics, where particles routinely travel above `0.99c`.

## Mass-energy equivalence

{math}E = mc^2{/math}

**What it means**: mass and energy are the same quantity in different units — `m` here is an object's *rest mass*, and `E` is the energy equivalent locked up in that mass alone (not counting kinetic energy). Because `c²` is enormous (~9×10¹⁶ m²/s²), even tiny amounts of mass correspond to huge amounts of energy — the basis of nuclear fission/fusion energy release, where a small measured mass deficit between reactants and products shows up as released energy.

**When it matters**: always true, but only *observable* as a mass change when the energy involved is enormous relative to the rest mass — chemical reactions lose an immeasurably tiny fraction of a gram's worth of mass-energy; nuclear reactions lose a measurable fraction of a percent.

## Full energy-momentum relation

{math}E^2 = (pc)^2 + (mc^2)^2{/math}

**What it means**: the general relationship between total energy `E`, momentum `p`, and rest mass `m`, valid for everything from stationary massive particles to massless particles. Two useful limits fall out of it: for an object at rest (`p = 0`), it reduces to `E = mc²`; for a massless particle like a photon (`m = 0`), it reduces to `E = pc`.

**When it matters**: essential in particle physics where "rest mass" and "kinetic energy" are comparable in size (high-energy collisions), and it's the only one of these that correctly handles massless particles at all — `E = mc²` alone gives `E = 0` for a photon, which is wrong.

## Relativistic momentum

{math}p = \gamma m v{/math}

**What it means**: momentum isn't simply `mv` once `γ` departs from 1 — it grows faster than velocity as `v` approaches `c`, which is exactly why no massive object can be accelerated to `c`: it would take infinite momentum (and infinite energy) to get there.

**When it matters**: same `γ` threshold as above; below ~10% of `c` it's indistinguishable from classical momentum `p = mv`.

## Relativistic velocity addition

{math}u = \frac{u' + v}{1 + \dfrac{u'v}{c^2}}{/math}

**What it means**: velocities don't simply add the way they do in everyday experience. If an object moves at `u'` inside a frame that itself moves at `v` relative to you, this formula (not plain `u = u' + v`) gives the correct combined velocity `u` — and it guarantees the result never exceeds `c`, however close `u'` and `v` individually get to it.

**When it matters**: negligible at everyday speeds (the denominator's second term is essentially zero, so it reduces to ordinary addition); becomes essential once either speed is a meaningful fraction of `c` — e.g. combining the speed of light emitted from a fast-moving source with the source's own speed.

## Schwarzschild radius (general relativity, brief)

{math}r_s = \frac{2GM}{c^2}{/math}

**What it means**: the radius to which a given mass `M` would need to be compressed for its escape velocity to reach `c` — i.e. for it to become a black hole. `G` is the gravitational constant. Any mass has a Schwarzschild radius in principle; it's only physically relevant for masses actually compressed that far (collapsed stellar cores, supermassive black holes).

**When it matters**: irrelevant for everyday objects (Earth's Schwarzschild radius is about `9 mm` — it would need to be crushed to a marble to become a black hole, which nothing currently does to it); central to understanding black hole event horizons and to general-relativistic corrections needed near very dense masses, including part of the correction GPS satellites need alongside special-relativistic time dilation.

## Quick reference table

| Quantity              | Formula                                                 | Negligible below                     |
| :-------------------- | :------------------------------------------------------ | :----------------------------------- |
| Lorentz factor        | {math inline="true"}\gamma = 1/\sqrt{1-v^2/c^2}{/math}  | ~10% c                               |
| Time dilation         | {math inline="true"}\Delta t = \gamma \Delta t_0{/math} | ~10% c                               |
| Length contraction    | {math inline="true"}L = L_0/\gamma{/math}               | ~10% c                               |
| Mass-energy           | {math inline="true"}E = mc^2{/math}                     | n/a — always true, rarely measurable |
| Energy-momentum       | {math inline="true"}E^2 = (pc)^2 + (mc^2)^2{/math}      | n/a — reduces to `E=mc²` at rest     |
| Relativistic momentum | {math inline="true"}p = \gamma m v{/math}               | ~10% c                               |
| Velocity addition     | {math inline="true"}u = \dfrac{u'+v}{1+u'v/c^2}{/math}  | speeds well under c                  |
| Schwarzschild radius  | {math inline="true"}r_s = 2GM/c^2{/math}                | ordinary (non-collapsed) densities   |
