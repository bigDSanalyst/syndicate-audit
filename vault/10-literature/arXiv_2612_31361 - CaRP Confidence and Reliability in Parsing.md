---
aliases: ["CaRP: Confidence and Reliability in Parsing"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.31361"
url: "http://arxiv.org/abs/2612.31361v1"
published: "2026-12-18T18:59:47Z"
ingested: "2026-12-21T14:21:02Z"
authors:
  - "Morgan Fung"
  - "Mohammed Wazir Adain"
  - "Ritvik Pandey"
---

# CaRP: Confidence and Reliability in Parsing

## Abstract

> Document parsers can achieve high overall accuracy while still making errors in individual words
> and blocks. Confidence scores are intended to indicate the reliability of these predictions.
> Despite this, well-calibrated scores can still provide little information about which
> predictions are wrong. We introduce CaRP (Confidence and Reliability in Parsing), a benchmark
> for evaluating calibration, error discrimination, and high-confidence errors at the word and
> block levels. We define the correctness target used to evaluate each confidence score and
> specify which parsed outputs are included in our analysis. We evaluate three specialized parsing
> providers and two prompted vision-language models on 300 PDFs spanning 644 pages. We assess
> words by agreement with aligned ground-truth text. For blocks, we use normalized character
> similarity for calibration and apply a similarity threshold to identify errors. Reviewing words
> with confidence below 0.95 would have flagged 36.17% of scored words and missed 16.82% of
> observed word errors for one parser. For another, the same cutoff would have flagged 0.19% of
> scored words and missed 96.05% of errors.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

