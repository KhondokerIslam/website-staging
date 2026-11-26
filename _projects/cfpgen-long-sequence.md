---
title: "Protein Language Model on Long Sequence Generation"
order: 2
thumbnail: /assets/img/projects/cfpgen-long.svg
summary: >-
  An evaluation of whether multi-constraint conditioning in CFP-Gen improves the
  generation of long proteins (1,000–2,000 residues), compared against the
  unconditional DPLM baseline.
topics: [Protein LMs, Long-Sequence Generation, Diffusion LMs, Conditional Generation]
stack: [CFP-Gen (650M), DPLM, Swiss-Prot, InterPro]
context: "Term paper, Machine Learning for NLP (Prof. Dr. Dietrich Klakow), Saarland University, February 2026"
authors:
  - name: Khondoker Ittehadul Islam
    me: true
links:
  report: /assets/reports/Khondoker_Islam_eval_cfpgen.pdf
---

## Overview

Long-context generation is a known limitation of language models. This project asks
whether the same limitation holds for state-of-the-art protein language models (PLMs),
and specifically: **does multi-constraint conditioning improve generalisation to long
protein sequences (over 1,000 residues), or does it amplify long-context limitations?**

## Setup

- **Model:** CFP-Gen, a multi-constraint conditional generation framework built on the
  DPLM backbone. The pretrained 650M-parameter model is used, trained on 103,939
  Swiss-Prot sequences annotated with 1,154 InterPro (IPR) domains, together with Gene
  Ontology and enzyme annotations.
- **Baseline:** the unconditional DPLM.
- **Decoding:** the default `gumbel_argmax` sampling strategy.

## Data

- Approximately 37,000 Swiss-Prot entries with IPR annotations were collected.
- Sequences of 1,000–2,000 amino acids were retained; overlap with the CFP-Gen
  training set and samples whose IPR annotations were entirely unseen during training
  were removed.
- Sequences are grouped into five length bins: 1000–1200, 1200–1400, 1400–1600,
  1600–1800 and 1800–2000 residues.

## Evaluation

Following the CFP-Gen protocol, similarity between generated and real sequences is
measured with **Mean Reciprocal Rank (MRR, &uarr;)** and **Maximum Mean Discrepancy
(MMD, &darr;)**.

| Model | MRR &uarr; | MMD &darr; |
|---|---|---|
| DPLM (baseline) | 0.007 | **0.324** |
| CFP-Gen | 0.007 | 0.466 |

## Findings

- CFP-Gen matches DPLM on ranking (MRR) but shows weaker distributional fidelity (MMD)
  on long sequences.
- Both models degrade roughly linearly with length; CFP-Gen declines faster than
  linearly in the longest bins, whereas DPLM shows negligible degradation there.
- The number of unseen IPR annotations varies little across length bins, so missing
  constraints alone do not explain the degradation.

## Conclusion

Adding biological constraints does not resolve long-sequence generation in PLMs, and
constraint embeddings may not propagate effectively across extended contexts. Future
work could explore hierarchical modelling, segment-wise diffusion, memory-efficient
attention and length-aware training objectives.
