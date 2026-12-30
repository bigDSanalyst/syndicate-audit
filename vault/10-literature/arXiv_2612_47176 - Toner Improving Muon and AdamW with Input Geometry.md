---
aliases: ["Toner: Improving Muon and AdamW with Input Geometry"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.47176"
url: "http://arxiv.org/abs/2612.47176v1"
published: "2026-12-29T18:55:38Z"
ingested: "2026-12-30T13:43:20Z"
authors:
  - "Mohamad Amin Mohamadi"
  - "Kaiyue Wen"
  - "Tianhao Wang"
  - "Zhiyuan Li"
---

# Toner: Improving Muon and AdamW with Input Geometry

## Abstract

> In transformers, layer inputs are strongly anisotropic: they have much larger components along a
> few directions than along the rest. Yet standard pretraining optimizers such as Muon and AdamW
> do not explicitly account for this input geometry. We introduce Toner, a lightweight
> preconditioning rule that uses each layer's running input second moment to construct updates in
> transformed coordinates where layer inputs are better conditioned and map them back to the
> original weights. Applied to Muon (MuonT), this places inverse powers of the input second moment
> before and after orthogonalization, paired with weight decay shaped by the outer factor.
> Although the coordinate derivation uses equal exponents on both sides, the inner and outer
> factors play distinct roles: the inner factor primarily reorients the update, while the outer
> factor rescales output changes along each input direction. Decoupling the two exponents to use
> stronger inner than outer preconditioning works markedly better in practice. The same
> preconditioning rule extends to AdamW (AdamT) with equal exponents. Across Marin and modded-
> nanoGPT pretraining, MuonT (up to 1.2B parameters) and AdamT (up to 520M) match or improve on
> their base optimizers, with larger gains at larger batch sizes. At 1.2B, MuonT saves an
> estimated 13.0% of tokens at a 4M-token batch while adding under 2% to training time, and 22.5%
> at an 8M-token batch; at 130M, it beats Muon using one-third fewer updates at the same token
> budget.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

