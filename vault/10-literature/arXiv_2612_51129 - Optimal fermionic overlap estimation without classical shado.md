---
aliases: ["Optimal fermionic overlap estimation without classical shadows"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.51129"
url: "http://arxiv.org/abs/2612.51129v1"
published: "2026-12-31T18:44:49Z"
ingested: "2027-01-01T14:33:07Z"
authors:
  - "Aaron Fitzpatrick"
  - "Gerardo Adesso"
  - "Aaron Miller"
  - "Guillermo García-Pérez"
---

# Optimal fermionic overlap estimation without classical shadows

## Abstract

> Many quantum algorithms for chemistry and materials need only the overlaps of a trial state,
> prepared on a quantum computer, with many classically known Slater determinants, often chosen
> only after the experiment. Most approaches to overlap estimation rely on some classical shadow
> variant. We introduce \textit{Equinox}, a protocol that computes these overlaps from a single
> measurement setting where each qubit is measured in the equatorial plane of its Bloch sphere,
> thus requiring no entangling gates. Each shot yields an unbiased estimator of all overlaps,
> computed classically through one Pfaffian. Equinox offers four advantages over shadow-based
> approaches: (i) entangling-gate-free measurement, versus $O(n^2)$ gates for standard fermionic
> shadows; (ii) optimal-on-average estimator variance that does not grow with system size; (iii)
> orders-of-magnitude faster, numerically stable classical post-processing, with faster quantum
> hardware execution; and (iv) no ancilla needed even for odd particle numbers. In exact
> benchmarks at half filling on $8$ to $48$ qubits, matchgate and orbital-rotation shadows require
> $2$ to $18$ times more shots than Equinox. We test the protocol on a superconducting device with
> no noise mitigation. For a $20$-qubit H$_{10}$ trial state, Equinox recovers the noiseless
> quantum-classical auxiliary-field quantum Monte Carlo (QC-AFQMC) and tailored coupled-cluster
> energies within statistical error, whereas matchgate shadows with the same number of shots
> cannot resolve even the largest overlaps. For a stretched $24$-qubit H$_{12}$ chain, Equinox
> resolves overlaps in circuits of up to $415$ two-qubit gates, and QC-AFQMC converges to
> $0.9\pm2.9$ mHa below the active-space density matrix renormalisation group energy.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

