# Delayed Alternating Quantum Collision Models

Diploma thesis (*Diploma di licenza triennale*), Scuola Universitaria Superiore IUSS Pavia, A.Y. 2024/25.
Supervisor: Prof. Giacomo Guarnieri.

**[Read the thesis (PDF)](thesis_Tatulli.pdf)**


<br>

<p align="center">
  <img src="figures/dacm_conveyor_belts.svg" width="95%">
  <br>
  <em>Pictorial rendition of the model. The system (green) interacts with each ancilla (red or blue) as long as the interaction window of the ancilla overlaps with the system brick. Once the interaction is over, the ancilla is discarded.</em>
</p>

<br>


## Overview

Collision models describe an open quantum system by replacing its environment with a stream of small auxiliary systems (*ancillae* or *ancillas*), which interact with the system one after the other through short "collisions".

The thesis introduces the **Delayed Alternating Collision Model (DACM)**, in which a qubit $S$ interacts with two trains of thermal qubit ancillas, $A$ and $B$, at different temperatures, with one delayed with respect to the other. Depending on the delay, the two interactions can be simultaneous, partially overlapping or strictly alternating. The thesis studies both the dynamics and the thermodynamics of the model, analytically and numerically.


## The model

The system $S$ and all the ancillas are qubits, with level spacings $\omega_S$ and $\omega_{AB}$ respectively. The ancillas of type $A$ and $B$ are prepared in Gibbs states at inverse temperatures $\beta_A$ and $\beta_B$, and interact with $S$ through two-body interactions, with coupling strengths $J_k^A$ and $J_k^B$ along each axis $k = x, y, z$.

The structure of the evolution is determined by three time parameters:
- $\Delta t$, the duration of each collision;
- $\Delta t_{\mathrm{free}}$, the downtime between two consecutive collisions of the same type;
- $\tau$, the delay of the $B$ ancillas with respect to the $A$ ancillas.

## Main results

### Dynamics

We define three settings, which differ in the assignment of the time parameters:


<br>

| Setting | Downtime  | Structure of a cycle |
|:---:|---|---|
| **A** | both $A$ and $B$ | four steps, with a free evolution of $S$ at the end |
| **B** | none | two steps, $S$ interacts with two ancillas at all times (after an initial interaction with $A$ only) |
| **C** | only $A$ | four steps (for $\Delta t_{\mathrm{free}} = \Delta t$), each cycle using one $A$ ancilla and two $B$ ancillas (after an initial interaction with $A$ only) |


<br>

The dynamical map is derived for all of them. The numerical simulations and the thermodynamics focus on **Setting A**, where $0 \le \tau \le \min\lbrace \Delta t, \Delta t_{\mathrm{free}} \rbrace$ and every cycle consists of the same four steps:

<br>

<p align="center">
  <img src="figures/setting_a_cycle.svg" width="85%">
  <br>
  <em>A cycle of Setting A. The system interacts with A only (I), with both A and B (II), with B only (III), and finally evolves freely (IV).</em>
</p>


<br>

For $\tau > 0$ the system does not relax to a steady state. Its coherences vanish, while its populations reach a **limit cycle**: they keep oscillating, taking the same values at every cycle, as $S$ is alternately driven by two types of ancillas at different temperatures, and never thermalizes with either of them.

The amplitude of the limit cycle grows with the delay, so that the DACM interpolates between two known collision models. For $\tau = 0$ the two interactions are simultaneous and the oscillation disappears: if there is also no downtime, a suitable choice of the ancilla states and of the couplings recovers the two-bath model of McElvogue *et al.* [1]. For $\tau = \Delta t = \Delta t_{\mathrm{free}}$ the two interactions never overlap, and we recover the Alternating Collision Model (ACM) [2].

### Thermodynamics

We derive the relevant thermodynamic quantities (work, heat, internal energy, entropy production and its rate) at each step of the cycle, and simulate them for Setting A. We prove that the first law of thermodynamics holds at each step, and that the entropy production of a complete cycle is non-negative.

<br>

<p align="center">
  <img src="figures/work_heat_internal_energy.svg" width="85%">
  <br>
  <em>Work (blue), heat (red) and change in internal energy (green) at each step, over 200 cycles. The inset shows the last three cycles.</em>
</p>

<br>

After a transient, these quantities reach a limit cycle as well. The variation of internal energy oscillates around zero, while work and heat have a positive average, and the limit cycle is out of equilibrium.

## Repository structure

```text
delayed-alternating-collision-model/
├── README.md
├── thesis_Tatulli.pdf    # full text of the thesis (in English)
└── figures/              # figures used in this README
```

## Status and code

This work is currently being revised and extended into a review, under the supervision of Prof. Giacomo Guarnieri and with the contribution of other collaborators. A link to the manuscript will be added here as soon as the preprint is available, and the complete simulation code will be released together with it.



## Figures

All the figures are original. The illustrations were made with [TikZ](https://github.com/pgf-tikz/pgf), the plots with Wolfram Mathematica, using the [Melt](https://melt1.notion.site) library by Prof. Gabriel T. Landi.

Their use is permitted **provided that authorization is granted by the author**. If you wish to use the pictures, please [open an issue](../../issues/new).

## References

1. R. McElvogue, A. K. Mitchell, G. T. Landi and S. Campbell, *Nonequilibrium steady states in multibath quantum collision models*, [Phys. Rev. A **113**, 022206 (2026)](https://doi.org/10.1103/ypyy-ql4c), [arXiv:2507.13860](https://arxiv.org/abs/2507.13860).
2. E. Proserpio, *Alternating multi-bath quantum collision models*, Bachelor's thesis, University of Pavia (2025), unpublished.
