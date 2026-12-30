---
aliases: ["Stability at the free-space limit of FDTD schemes for the wave equation on arbitrary staircased domains"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.47179"
url: "http://arxiv.org/abs/2612.47179v1"
published: "2026-12-29T18:57:01Z"
ingested: "2026-12-30T13:43:20Z"
authors:
  - "Jan Wouter Smits"
---

# Stability at the free-space limit of FDTD schemes for the wave equation on arbitrary staircased domains

## Abstract

> Finite-difference time-domain (FDTD) schemes are widely used to simulate room acoustics. Their
> time step is limited by a stability condition, which in free space follows from von Neumann
> analysis. For bounded domains such as rooms, stability up to the free-space limit has been
> proven only for a few schemes. For the face-centered cubic scheme and the commonly used
> interpolated schemes, the proven limit is 18% to 24% lower, although simulations at the free-
> space limit show no sign of instability. We prove that with one-sided boundary closures, any
> two-step (leapfrog) FDTD scheme with non-negative stencil coefficients that is stable in free
> space is also stable on a staircased domain of arbitrary shape. The result holds for rigid walls
> and for passive, frequency-dependent impedance walls integrated with the trapezoidal rule. The
> proof embeds the domain in a periodic one and uses standard eigenvalue inequalities for
> symmetric matrices. The free-space limit can thus be used for any geometry, without computing
> eigenvalues. Numerical examples illustrate stability at the free-space limit, and show that it
> can be lost with centered closures or with negative coefficients.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

