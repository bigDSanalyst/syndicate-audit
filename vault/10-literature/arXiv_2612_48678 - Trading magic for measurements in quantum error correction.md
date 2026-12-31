---
aliases: ["Trading magic for measurements in quantum error correction"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.48678"
url: "http://arxiv.org/abs/2612.48678v1"
published: "2026-12-30T15:40:13Z"
ingested: "2026-12-31T13:56:06Z"
authors:
  - "Zhenhuan Liu"
  - "Boren Gu"
  - "Zi-Wen Liu"
---

# Trading magic for measurements in quantum error correction

## Abstract

> Quantum error correction relies on measurements to extract error syndromes, yet they can incur
> substantial noise and latency on realistic physical platforms. We show that magic gates can
> reduce the number of measurements by enabling coherent evaluation of nonlinear correction rules,
> but a fundamental tradeoff limits how many measurements a given amount of magic can replace. For
> any $[\![n,k,d]\!]$ stabilizer code, exact recovery at the full correction radius requires
> $M+T=Ω(d)$, where $M$ and $T$ denote the worst-case counts of binary Pauli measurements and
> elementary magic gates, respectively. This bound holds even when the two types of operations are
> interleaved adaptively. A stronger $Ω(d+k)$ lower bound applies to $T$ alone when few
> measurements are used and to $M+T$ at any measurement budget when both resources have constant
> effective weight. Motivated by this tradeoff, we define the recovery complexity of a stabilizer
> code as the minimum of $M+T$ over all exact decoders. For constant-rate codes with $d\geq5$, the
> parameters $n$, $k$, and $d$ fully determine how the recovery complexity scales. At vanishing
> rate, however, we construct different families of codes sharing the parameters $[\![d^2,1,d]\!]$
> in which varying the code structure alone yields every scaling from $Θ(d)$ to $Θ(d\log d)$.
> These results connect the resource theory of magic to quantum error correction by quantifying
> the cost of replacing classical feedback with coherent control.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

