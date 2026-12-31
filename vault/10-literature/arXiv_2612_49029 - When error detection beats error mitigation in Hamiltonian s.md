---
aliases: ["When error detection beats error mitigation in Hamiltonian simulation"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.49029"
url: "http://arxiv.org/abs/2612.49029v1"
published: "2026-12-30T18:19:56Z"
ingested: "2026-12-31T13:56:06Z"
authors:
  - "Yichen Xie"
  - "Songqinghao Yang"
---

# When error detection beats error mitigation in Hamiltonian simulation

## Abstract

> Simulating quantum dynamics on near-term and early fault-tolerant processors requires
> suppressing gate noise without the heavy qubit cost of full error correction. Two common
> approaches are quantum error detection (QED), which adds check gates and discards faulty runs,
> and probabilistic error cancellation (PEC), which removes noise on average at an exponential
> sampling cost. Yet benchmarks usually compare them by shot variance or logical fidelity, leaving
> unclear which method actually uses fewer physical gates to reach a target accuracy. Counting
> total physical CNOTs needed to reach a root-mean-square error of 0.01 across seven Trotterized
> spin and fermion models, we show that lower variance often fails to save gates. Even though
> compiled gate counts accurately predict where Iceberg-code QED beats unencoded PEC in variance,
> errors that slip past the checks leave a systematic bias that already exceeds 0.01 at over half
> of those crossovers. Combining QED with a targeted PEC inverse that cancels only undetected
> faults suppresses this bias without paying to cancel errors that checks already discard. An
> exact finite-sample analysis of the resulting ratio estimator shows that this hybrid cuts four-
> spin CNOT costs against exact evolution by 2.9x to 3.8x when encoding adds few gates (XXZ and
> fermion ring), but loses to unencoded methods when local fields inflate the circuit (transverse-
> field Ising). On noisy hardware, stopping failed runs early recovers most of the CNOT efficiency
> lost to 1% mid-circuit readout errors, whereas generic qubit routing on sparse chips introduces
> undetected faults inside check circuits. Finally, by tracking only the four stabilizer syndrome
> outcomes in time linear in the gate count, we select the check schedule and guarantee more than
> twofold CNOT savings over termwise-compiled, gatewise PEC on four-spin XXZ beforehand, without
> simulating the quantum state.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

