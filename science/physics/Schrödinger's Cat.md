---
theme: default
version: 1.0
tags: [physics, quantum-mechanics, thought-experiment, reference]
plugins: [com.thoughtasylum.math]
---

# Schrödinger's Cat



## Origin and actual point

<div style="float: right; margin: 0 0 1em 1em;">
<svg xmlns="http://www.w3.org/2000/svg"
     viewBox="0 0 600 500"
     width="150"
     height="125">

  <!-- Box -->
  <path d="M100 190 L300 110 L500 190 L500 390 L300 460 L100 390 Z"
        fill="#c9955a"
        stroke="#222"
        stroke-width="10"
        stroke-linejoin="round"/>

  <!-- Inside of box -->
  <path d="M100 190 L300 110 L500 190 L300 270 Z"
        fill="#8b633d"
        stroke="#222"
        stroke-width="10"
        stroke-linejoin="round"/>

  <!-- Left flap -->
  <path d="M100 190 L40 105 L240 35 L300 110 Z"
        fill="#d9aa70"
        stroke="#222"
        stroke-width="10"
        stroke-linejoin="round"/>

  <!-- Right flap -->
  <path d="M300 110 L360 35 L560 105 L500 190 Z"
        fill="#d9aa70"
        stroke="#222"
        stroke-width="10"
        stroke-linejoin="round"/>

  <!-- Cat -->
  <path d="M215 250
           L215 190
           L235 145
           L275 175
           L300 165
           L325 175
           L365 145
           L385 190
           L385 250 Z"
        fill="#f5f5f5"
        stroke="#222"
        stroke-width="9"
        stroke-linejoin="round"/>

  <!-- Cat eyes -->
  <circle cx="260" cy="205" r="9" fill="#222"/>
  <circle cx="340" cy="205" r="9" fill="#222"/>

  <!-- Cat nose -->
  <path d="M294 220 Q300 215 306 220 L300 227 Z"
        fill="#222"/>

  <!-- Cat mouth -->
  <path d="M300 227 Q294 237 285 237
           M300 227 Q306 237 315 237"
        fill="none"
        stroke="#222"
        stroke-width="4"
        stroke-linecap="round"/>

  <!-- Whiskers -->
  <path d="M285 222 L245 215
           M285 231 L243 231
           M315 222 L355 215
           M315 231 L357 231"
        fill="none"
        stroke="#222"
        stroke-width="4"
        stroke-linecap="round"/>

  <!-- Box front edge -->
  <path d="M100 190 L300 270 L500 190"
        fill="none"
        stroke="#222"
        stroke-width="10"
        stroke-linejoin="round"/>
</svg>
</div>

Erwin Schrödinger devised it in 1935 (in the same paper that introduced the term *Verschränkung*, "entanglement") to highlight what he saw as an absurdity in the Copenhagen interpretation of quantum mechanics. Copenhagen holds that a quantum system stays in a **superposition** of states — described by the wavefunction {math inline="true"}\Psi{/math} — until a measurement "collapses" it into one definite outcome. Schrödinger's objection: if you let a quantum event directly trigger a macroscopic one, this same logic seems to force a large, everyday object into superposition too. He intended the scenario as a reductio ad absurdum — "look what your interpretation implies once you stop confining it to atoms" — not as a serious proposal about cats.

## The setup

A sealed, opaque box contains:

1. A **radioactive atom** with a known probability of decaying within an hour (a genuinely quantum, probabilistic event).
2. A **Geiger counter** monitoring it.
3. A mechanism that, if the counter registers a decay, shatters a vial of **poison** (or triggers a hammer onto it).
4. A **cat**.

If the atom decays, the poison is released and the cat dies. If it doesn't, the cat lives. Nobody outside the box can know which happened without opening it.

## Superposition of the trigger vs. the cat

| What's actually in superposition                                                                                                 | What pop culture often claims                     |
| :------------------------------------------------------------------------------------------------------------------------------- | :------------------------------------------------ |
| The **radioactive atom's decay state** — genuinely described, pre-measurement, as a superposition of "decayed" and "not decayed" | "The cat itself is simultaneously alive and dead" |

The quantum superposition belongs to the atom (or more precisely, the entangled chain: atom → counter → poison mechanism), not the cat. Strictly following naive Copenhagen logic *without qualification* would say the whole chain — atom, counter, poison, and cat — remains entangled and unresolved until observed, which *is* the uncomfortable conclusion Schrödinger was pointing at. But most physicists today regard "the cat is literally both alive and dead" as a category error: a cat is not an isolated quantum system, and treating it as one ignores what actually happens to superpositions at macroscopic scale (see below). The common "50/50 alive-dead cat" framing conflates a property of the microscopic trigger with a claim about the macroscopic cat.

## How decoherence resolves it

Modern quantum theory answers Schrödinger's challenge with **decoherence**: a quantum system essentially never stays isolated once it interacts with a large number of environmental degrees of freedom (air molecules, photons, the box material, the cat's own trillions of atoms). Those interactions rapidly entangle the system with its environment in a way that destroys the observable interference between "decayed" and "not decayed" branches — for a macroscopic object, this happens far faster than any timescale we could ever notice.

Practically: the cat is never in a coherent, interfering superposition of alive and dead — it's either alive or dead *very quickly* after the trigger fires (i.e. effectively before the box is ever opened), the outcome just isn't *known* to an outside observer until then. Decoherence explains why we never see macroscopic superpositions in everyday life without needing to invoke a special "observer causes collapse" event — the environment itself does the work.

## Why it stuck in pop culture

It survives as shorthand for "two contradictory things being true until you check" despite that not being Schrödinger's point — a vivid, visual image (a cat!) proved far more memorable and quotable than the interpretational subtlety it was built to criticise, and the paradox is easy to state even though the physics resolving it (decoherence, entanglement) is not.
