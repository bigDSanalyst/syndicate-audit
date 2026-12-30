---
aliases: ["Quantum Simulation of Heavy Element Chemistry with the X2C Hamiltonian"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.47183"
url: "http://arxiv.org/abs/2612.47183v1"
published: "2026-12-29T18:59:14Z"
ingested: "2026-12-30T13:43:20Z"
authors:
  - "Rishabh Bhardwaj"
  - "Cianan Conefrey-Shinozaki"
  - "Alexander Kunitsa"
  - "Diksha Dhawan"
  - "Torin F. Stetina"
  - "John Golden"
---

# Quantum Simulation of Heavy Element Chemistry with the X2C Hamiltonian

## Abstract

> Quantum algorithms for chemistry have mostly targeted the nonrelativistic Coulomb Hamiltonian,
> which fails for heavy elements, where strong correlation and spin-orbit coupling require a
> nonperturbative treatment. The exact two-component (X2C) Hamiltonian captures relativistic
> effects but breaks $S^2$ and $S_z$ symmetry, requires complex-valued algebra, and reduces two-
> electron integral symmetry from eightfold to fourfold. These changes heavily penalize classical
> multireference solvers but add no qubits under standard fermion-to-qubit mappings such as
> Jordan-Wigner. This favors quantum simulation if compact representations and efficient
> algorithms keep gate counts low. We generalize block-invariant symmetry shifts (BLISS) and
> double factorization to complex two-electron integrals that need not be positive semidefinite.
> We develop signed complex double factorization ($\mathbb{C}$-XDF) for qubitization and complex
> compressed double factorization ($\mathbb{C}$-CDF) for near-integrable Trotterization
> ($\mathbb{C}$-PRINT). We also adapt fully and partially randomized Pauli evolution using a novel
> shared phase-gradient register. Each method absorbs the reduced symmetry at modest constant-
> factor cost. Using PennyLane's resource-estimation tools, we benchmark these methods for
> estimating the ground-state energy of the uranium dimer (U$_2$) to chemical accuracy in a
> classically demanding CAS(12, 52) active space. We find complementary space-time tradeoffs:
> qubitization minimizes total gate count ($3.30 \times 10^{10}$ Toffolis, 355 logical qubits),
> $\mathbb{C}$-PRINT minimizes qubit count (130 qubits, $1.53 \times 10^{11}$ Toffolis), and
> partial randomization minimizes coherent circuit depth (longest circuit $5.02 \times 10^8$
> Toffolis, total $1.58 \times 10^{11}$, 131 qubits). U$_2$ thus emerges as a classically
> challenging yet cost-effective benchmark for fault-tolerant quantum computing.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

