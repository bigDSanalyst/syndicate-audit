---
aliases: ["Simplicity: A Filtered LFSR Stream Cipher for Hybrid Homomorphic Encryption"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.49159"
url: "http://arxiv.org/abs/2612.49159v1"
published: "2026-12-30T18:59:56Z"
ingested: "2026-12-31T13:56:09Z"
authors:
  - "Antonio Guimarães"
  - "Chunlei Li"
  - "Pierrick Méaux"
---

# Simplicity: A Filtered LFSR Stream Cipher for Hybrid Homomorphic Encryption

## Abstract

> Hybrid Homomorphic Encryption (HHE) combines fully homomorphic encryption with a symmetric
> primitive to reduce client-side overhead in privacy-preserving computation. The homomorphic
> evaluation of the symmetric primitive is a fundamental cost that directly impacts transciphering
> latency and throughput. While recent works have revisited standard ciphers such as AES under
> modern FHE schemes, dedicated HHE-oriented designs remain significantly faster. We introduce
> Simplicity, a new stream cipher designed specifically for HHE. Simplicity follows the filtered
> LFSR paradigm and is built around a new class of weightwise quadratic Boolean functions. Unlike
> previously studied constructions, this class guarantees algebraic immunity at least d+1,
> enabling parameter regimes in which the immunity scales linearly with the number of variables.
> We establish balancedness, derive lower bounds on nonlinearity, and provide both lower and upper
> bounds on algebraic immunity, yielding explicit resistance guarantees against algebraic and fast
> algebraic attacks. To enable efficient homomorphic evaluation, we introduce a coding-theoretic
> technique for reconstructing LFSR states with bounded noise growth, based on linear codes with
> small covering radius. Combined with an optimized filter-function evaluation strategy, this
> approach significantly reduces the number of ciphertext multiplications. For 128-bit security
> parameters, Simplicity achieves a single-threaded transciphering latency of 4.8 ms per bit in
> its fastest configuration, a 7.3x improvement over Nostalgia (ToSC'25) and up to a 38.4x
> improvement over Transistor (CRYPTO'25), while providing stronger provable algebraic guarantees.
> With 2 threads, latency drops to 2.6 ms. These results suggest that filtered LFSRs, when
> carefully dimensioned and analyzed, remain a competitive and principled foundation for HHE-
> oriented symmetric design.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

