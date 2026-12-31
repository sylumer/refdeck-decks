---
theme: default
version: 1.0
tags: [physics, quantum-mechanics, schrodinger, reference]
plugins: [com.thoughtasylum.math]
---

# The Schrödinger Equation

The central equation of non-relativistic quantum mechanics — it plays the role Newton's second law ({math inline="true"}F=ma{/math}) plays in classical mechanics: given the situation at a moment in time, it tells you how the system evolves from that point forward.

## Time-dependent form

{math}i\hbar\frac{\partial}{\partial t}\Psi(x,t) = \hat{H}\Psi(x,t){/math}

The general form — describes how the quantum state evolves over time.

| Symbol                                                 | Meaning                                                                                           |
| :----------------------------------------------------- | :------------------------------------------------------------------------------------------------ |
| {math inline="true"}\Psi(x,t){/math}                   | The **wavefunction** — encodes everything that can be known about the system's state              |
| {math inline="true"}i{/math}                           | The imaginary unit — the wavefunction is inherently complex-valued                                |
| {math inline="true"}\hbar{/math}                       | The reduced Planck constant, {math inline="true"}h/2\pi \approx 1.0546 \times 10^{-34}{/math} J·s |
| {math inline="true"}\hat{H}{/math}                     | The **Hamiltonian operator** — represents total energy (kinetic + potential)                      |
| {math inline="true"}\frac{\partial}{\partial t}{/math} | Rate of change of the wavefunction with time                                                      |

## Time-independent form

{math}\hat{H}\psi(x) = E\psi(x){/math}

Used when the potential doesn't change with time (a huge and common special case — atoms, molecules, particles in static fields). This is an **eigenvalue equation**: applying the Hamiltonian to a "stationary state" {math inline="true"}\psi(x){/math} just returns that same state scaled by a number.

| Symbol                             | Meaning                                                                                |
| :--------------------------------- | :------------------------------------------------------------------------------------- |
| {math inline="true"}\psi(x){/math} | The spatial part of the wavefunction for a stationary state                            |
| {math inline="true"}E{/math}       | The **energy eigenvalue** — one of the allowed, quantised energy values for the system |

Because the equation only admits solutions at specific values of {math inline="true"}E{/math}, this is *why* atoms have discrete energy levels rather than a continuum — quantisation falls out of the maths rather than being assumed.

## What the wavefunction physically means

{math inline="true"}\Psi{/math} itself isn't directly observable or measurable — it's a probability amplitude. What connects it to anything measurable is the **Born rule**: the square of its magnitude gives a probability *density*.

{math}P(x) = |\Psi(x,t)|^2{/math}

Concretely: {math inline="true"}|\Psi(x,t)|^2\,dx{/math} is the probability of finding the particle between {math inline="true"}x{/math} and {math inline="true"}x + dx{/math} at time {math inline="true"}t{/math}. Integrating {math inline="true"}|\Psi|^2{/math} over all space must equal 1 (the particle has to be *somewhere*) — this normalisation condition is what pins down the wavefunction's overall scale.

## Worked case: particle in a box (infinite square well)

The simplest non-trivial system, and the standard first example. A particle confined to {math inline="true"}0 \le x \le L{/math} by walls of infinite potential (zero probability of escape).

**Setup**: solve the time-independent equation with {math inline="true"}V(x) = 0{/math} inside the box and {math inline="true"}V(x) = \infty{/math} outside, plus the boundary condition {math inline="true"}\psi(0) = \psi(L) = 0{/math} (the wavefunction must vanish at the walls).

**Result**: only a discrete ladder of standing-wave solutions fits the boundary conditions, each with a quantised energy:

{math}E_n = \frac{n^2\pi^2\hbar^2}{2mL^2}, \quad n = 1, 2, 3, \dots{/math}

Energy comes only in these specific steps — never in between — and the lowest allowed energy ({math inline="true"}n=1{/math}) is *not* zero (zero-point energy). Shrinking the box ({math inline="true"}L{/math} smaller) pushes every energy level higher, which is the same mechanism behind why confining electrons more tightly (smaller atoms, smaller quantum dots) raises their energy.

## Notes

- "Solving the Schrödinger equation" for a real system (an atom, a molecule) generally means finding the allowed {math inline="true"}\psi{/math} and {math inline="true"}E{/math} pairs for a given Hamiltonian {math inline="true"}\hat{H}{/math} — exactly solvable only for a handful of idealised cases (particle in a box, harmonic oscillator, hydrogen atom); everything else is numerical or approximate.
- This is the non-relativistic equation — it doesn't account for special relativity or particle spin properly; the relativistic generalisations are the Klein-Gordon and Dirac equations.
