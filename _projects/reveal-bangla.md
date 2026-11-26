---
title: "REVEAL-Bangla: Cross-Lingual Multi-Step Reasoning Evaluation"
order: 4
thumbnail: /assets/img/projects/reveal-bangla.svg
summary: >-
  A human-translated Bangla subset of the REVEAL benchmark, used to compare
  English-centric and Bangla-centric small multilingual models on multi-step reasoning
  and to analyse how reasoning steps shape their predictions.
topics: [Multilingual Reasoning, Chain-of-Thought, Low-Resource NLP, Attribution]
stack: [Llama-3.2-1B, BanglaLlama-3.2-1B, mDeBERTa-v3, REVEAL]
venue: "BLP Workshop @ IJCNLP-AACL 2025"
authors:
  - name: Khondoker Ittehadul Islam
    me: true
  - name: Gabriele Sarti
affiliation: "Center for Language and Cognition (CLCG), University of Groningen"
links:
  paper: https://aclanthology.org/2025.banglalp-1.3.pdf
bibtex: |
  @inproceedings{islam-sarti-2025-reveal,
    title     = {{REVEAL}-{B}angla: A Dataset for Cross-Lingual Multi-Step Reasoning Evaluation},
    author    = {Islam, Khondoker Ittehadul and Sarti, Gabriele},
    booktitle = {Proceedings of the Second Workshop on Bangla Language Processing (BLP-2025)},
    year      = {2025},
    pages     = {31--43},
    url       = {https://aclanthology.org/2025.banglalp-1.3/}
  }
---

## Overview

Language models show strong multi-step reasoning abilities, yet these abilities are
evaluated predominantly in English. This work releases **REVEAL-Bangla**, a manually
translated Bangla version of a subset of the English REVEAL dataset containing both
binary and non-binary questions, and uses it for a controlled cross-lingual
comparison.

## Contributions

1. A human-translated Bangla multi-step reasoning dataset with gold answers.
2. A controlled evaluation of English-centric and Bangla-centric small models on
   English and Bangla.
3. A preliminary attribution analysis of how individual reasoning steps influence
   model answers.

## Dataset

- Examples are drawn from REVEAL, retaining those whose steps are logical or
  attributable to the provided Wikipedia evidence paragraphs.
- 104 unique questions, 188 evidence paragraphs and 355 reasoning steps; about 70% of
  questions are binary (yes/no).
- 751 texts were translated manually by a native Bangla speaker. A comparison with
  Google Translate showed weaker machine translations on sports content.

## Models

- **EngLlama:** Llama-3.2-1B-Instruct (English-centric).
- **BenLlama:** BanglaLlama-3.2-1B, fine-tuned from EngLlama (Bangla-centric).
- **Verifier:** mDeBERTa-v3-base-xnli is used to verify answers.

## Findings

- Each model performs better in its primary language.
- Providing reasoning steps generally improves accuracy: EngLlama gains +19.2 points
  in English, whereas BenLlama gains only +3.9 points in Bangla, and EngLlama's
  Bangla accuracy slightly decreases (35.6% &rarr; 33.7%).
- Reasoning context helps consistently on non-binary questions, while its effect on
  binary questions is uneven.
- Attribution indicates that later steps usually carry more influence on the answer.

## Conclusion

Chain-of-thought gains are limited in Bangla compared with English, suggesting that
low-resource languages require language-specific methods rather than direct transfer
of English-optimised techniques.
