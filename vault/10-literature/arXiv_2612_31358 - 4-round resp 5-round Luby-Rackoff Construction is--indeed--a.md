---
aliases: ["4-round (resp. 5-round) Luby-Rackoff Construction is--indeed--a qPRP (resp. qSPRP)"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.31358"
url: "http://arxiv.org/abs/2612.31358v1"
published: "2026-12-18T18:58:44Z"
ingested: "2026-12-21T14:21:02Z"
authors:
  - "Ritam Bhaumik"
---

# 4-round (resp. 5-round) Luby-Rackoff Construction is--indeed--a qPRP (resp. qSPRP)

## Abstract

> The Feistel network is one of the most widely studied construction techniques in symmetric-key
> cryptography, useful both for domain extension of a primitive and for constructing a permutation
> from an arbitrary (possibly non-invertible) round function. The first security proof was given
> by Luby and Rackoff (SICOMP '88), who showed that the balanced Feistel network with independent
> random round functions is a pseudorandom permutation (PRP) with three rounds and a strong
> pseudorandom permutation (SPRP) with four. The study of its security against quantum adversaries
> making superposition queries began much later, when the three-round construction was broken with
> only forward queries (Kuwakado and Morii, ISIT '10). This attack was later extended to four
> rounds when both forward and inverse queries are available (Ito et al., CT-RSA '19). On the
> proof side, Hosoyamada and Iwata (Asiacrypt '19) published a proof that four rounds are a
> quantum pseudorandom permutation (qPRP), but Bhaumik et al. (Asiacrypt '24) found a gap in it,
> and could recover only non-adaptive security. Adaptive security of four rounds has been open
> since. We show that four rounds suffice for adaptive qPRP security and five for quantum strong
> pseudorandomness (qSPRP). Both round counts are optimal. Specifically, for a balanced Feistel
> network on b-bit halves, we show that an adversary making q forward superposition queries
> distinguishes four rounds from a uniformly random permutation with advantage at most
> 1000(q+1)^3/2^(b/2), while for five rounds, an adversary making q queries, with the direction of
> each query in superposition, has advantage at most 104q^2/2^(b/2). Together with the known
> distinguishers, these results show that superposition access costs exactly one additional
> Feistel round in each model. The optimal number of queries for distinguishing either
> construction remains open.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

