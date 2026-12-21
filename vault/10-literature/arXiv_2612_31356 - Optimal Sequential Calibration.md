---
aliases: ["Optimal Sequential Calibration"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.31356"
url: "http://arxiv.org/abs/2612.31356v1"
published: "2026-12-18T18:58:13Z"
ingested: "2026-12-21T14:21:02Z"
authors:
  - "Georgy Noarov"
---

# Optimal Sequential Calibration

## Abstract

> We exactly characterize the minimax exponent $γ^*$ for sequential binary calibration in terms of
> the sign preservation with reuse (SPR) game and a closely related weighted game, and give an
> efficient anytime forecaster that attains this exponent without knowing its value. Against every
> adaptive adversary, the forecaster's cumulative $\ell_1$ calibration error is at most
> $T^{γ^*+o(1)}$ in expectation and with high probability. It randomizes over at most two
> forecasts per round, takes logarithmic time per round in the worst case and uses $O(T^{1/3})$
> space through round $T$. We next construct an oblivious adversary that forces expected error of
> at least $T^{γ^*-o(1)}$, even if the forecaster knows the joint distribution of the outcome
> probabilities in advance and sees each probability before forecasting. Thus adaptivity does not
> change the minimax calibration exponent. Finally, by deriving and analyzing two further
> characterizations of $γ^*$, we show that \[ 0.58008 < γ^* < 0.60791 . \]

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

