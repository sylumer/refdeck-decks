---
theme: default
version: 1.0
tags: [physics, mechanics, newtons-laws, reference]
plugins: [com.thoughtasylum.math]
---

# Newton's Laws of Motion

The three laws underpinning classical (non-relativistic) mechanics.

## First law — inertia

**Plain English**: an object keeps doing whatever it's already doing (staying still, or moving in a straight line at constant speed) unless something pushes or pulls on it.

**Formal statement**: a body remains at rest, or in uniform motion in a straight line, unless acted upon by a net external force.

**Misconception it corrects**: that objects need a continuous force to keep moving. Everyday experience (things roll to a stop) suggests motion "runs out" — but that's friction and air resistance acting as unnoticed external forces, not motion needing upkeep. In the near-absence of friction (ice, deep space), objects really do coast indefinitely.

**Worked example**: a hockey puck sliding across low-friction ice travels in a straight line at roughly constant speed for a long distance, slowing only very gradually — because the net horizontal force on it (friction) is tiny, though not zero. The motion is not simply "wearing off" by itself.

## Second law — force, mass, and acceleration

{math}F = ma{/math}

**Plain English**: how much an object accelerates depends on how hard you push it and how heavy it is — bigger force, more acceleration; bigger mass, less acceleration for the same force.

**Formal statement** (the more general, momentum-based form Newton actually used):

{math}F = \frac{dp}{dt}{/math}

where {math inline="true"}p = mv{/math} is momentum. `F = ma` is the special case where mass stays constant, since then {math inline="true"}\frac{d(mv)}{dt} = m\frac{dv}{dt} = ma{/math}. The momentum form matters when mass *isn't* constant — a rocket burning fuel, for instance.

| Symbol | Meaning           | Units          |
| :----- | :---------------- | :------------- |
| `F`    | Net force         | newtons (N)    |
| `m`    | Mass              | kilograms (kg) |
| `a`    | Acceleration      | m/s²           |
| `p`    | Momentum (`= mv`) | kg·m/s         |

**Misconception it corrects**: that force is proportional to *velocity* rather than *acceleration*. Constant force doesn't mean constant speed — it means constantly *changing* speed (constant acceleration), which is why a steadily-applied force on a coasting object keeps making it faster, not just keeping it moving.

**Worked example**: a 1000 kg car accelerates from rest to `20 m/s` in `10 s` ({math inline="true"}a = 2\ \text{m/s}^2{/math}). Required net force:

{math}F = ma = (1000)(2) = 2000\ \text{N}{/math}

## Third law — action and reaction

**Plain English**: forces always come in pairs — if you push on something, it pushes back on you just as hard, in the opposite direction.

**Formal statement**: for every action there is an equal and opposite reaction; if body A exerts a force on body B, body B exerts an equal and opposite force on body A.

**Misconception it corrects**: that action-reaction pairs cancel out and therefore nothing should ever move. They don't cancel because the two forces act on *different objects* — a force on you and a force on the wall don't sum to zero for either object individually, they just happen to be equal in size. Each object still responds to the forces acting on *it* per the second law.

**Worked example**: standing on a skateboard, you push backward on the ground with your foot; the ground pushes forward on you with an equal force, which is what actually propels you forward. A swimmer pushes water backward; the water pushes the swimmer forward. A rocket expels exhaust gas downward at high speed; the gas pushes the rocket upward with equal force — no external "something to push off" is needed, which is why rockets work in the vacuum of space.

## How the three fit together

The first law describes what happens with *no* net force (nothing changes). The second law quantifies what happens *with* a net force (it produces acceleration). The third law says forces never appear alone — whatever produces a force on one object always has an equal, opposite partner force acting back on whatever produced it.
