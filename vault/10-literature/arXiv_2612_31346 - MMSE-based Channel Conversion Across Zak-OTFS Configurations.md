---
aliases: ["MMSE-based Channel Conversion Across Zak-OTFS Configurations"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.31346"
url: "http://arxiv.org/abs/2612.31346v1"
published: "2026-12-18T18:53:55Z"
ingested: "2026-12-21T14:21:02Z"
authors:
  - "Faraz Barati"
  - "Ronny Hadani"
  - "Jeffrey G. Andrews"
---

# MMSE-based Channel Conversion Across Zak-OTFS Configurations

## Abstract

> Zak-transform-based orthogonal time frequency space (Zak-OTFS) modulation is a recently
> discovered waveform that is stable in dynamic environments for both communication and sensing.
> Zak-OTFS is really a family of waveforms, depending on the choice of pulse-shaping filter,
> information grid, and Doppler period. Regarding pulse shaping, a Sinc (or Sinc-like) filter is
> well-suited for data transmission and a more localized Gaussian filter is preferred for channel
> estimation and sensing. Using both, such as in integrated sensing and communication (ISAC), is
> difficult because the effective delay--Doppler (DD) channel observed with one filter cannot be
> used directly with another: the pilots and data using different filters leak into each other
> within a single frame. To overcome this, we propose a minimum mean squared error (MMSE) filter
> that maps a noisy effective-channel observation under one pulse-shaping filter, information
> grid, and DD period to a denoised estimate of the effective channel under another set of
> configurations. Importantly, the MMSE mapping does not require individual parameters of each
> propagation path. We further propose a single-frame structure with Gaussian-shaped pilots and
> Sinc-shaped data symbols, with closed-form pilot-data cross-channels that account for leakage
> and allows it to be mitigated. Simulations show improved spectral efficiency through better
> pilot utilization at low-to-moderate signal-to-noise ratio, with performance that can approach
> that of perfect channel state information.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

