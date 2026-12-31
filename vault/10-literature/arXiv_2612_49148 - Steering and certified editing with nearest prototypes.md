---
aliases: ["Steering and certified editing with nearest prototypes"]
tags: [literature/arxiv, status/triage]
arxiv_id: "2612.49148"
url: "http://arxiv.org/abs/2612.49148v1"
published: "2026-12-30T18:58:07Z"
ingested: "2026-12-31T13:56:09Z"
authors:
  - "Akshay Balsubramani"
---

# Steering and certified editing with nearest prototypes

## Abstract

> Editing a fact in a language model, or steering its hidden states, can disturb answers that
> should stay the same. We limit this with a few stored points in the model's representation
> space, called prototypes. To edit a fact, we store points for its subject and a vector that
> brings out the new answer. A vector is added only where a text's representation comes close to a
> stored point, and it is the vector of the nearest one. Each point's radius is half its distance
> to the closest reference text whose predictions must not change, so no radius is trained or
> tuned. One run of the unedited model shows which prompts are reached by an edit. All others are
> certified: up to rounding, their predictions stay the same, so only the reached ones need a new
> test. After $2{,}000$ CounterFact edits, Llama-3-8B-Instruct prefers the new answer to the old
> one on $96\%$ of rephrased questions, and its score on questions about related subjects falls by
> two percentage points. Only two of the published editors we compare match both scores, and they
> change the model's weights. The edits also work in three mixture-of-experts models. To steer a
> model that sorts texts into classes, we push its hidden states, so that chosen texts get a new
> label while the others keep theirs. Here the prototypes are the average hidden states of the
> classes, and a text's distances to them predict the strongest push that leaves its label
> unchanged. In two 7B models, with $95\%$ of these labels kept on average, this prediction and
> the model's confidence together allow more of the harmless pushes than the confidence alone.

---
## Reading Notes
*Annotations below. Update the status tag as you triage; the arxiv_id frontmatter must survive edits - it is the dedup key.*

