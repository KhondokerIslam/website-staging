---
title: "Argumentation Theory, Audio Modality and Data Enrichment in LLM-Based Fallacy Classification"
order: 6
thumbnail: /assets/img/projects/fallacy.svg
summary: >-
  A study of how argumentation-theory prompts, dialogue context and emotional-tone
  metadata from audio affect Qwen3-8B when classifying fallacies in U.S. presidential
  debates.
topics: [Fallacy Classification, Argumentation Theory, Multimodality, Chain-of-Thought]
stack: [Qwen3-8B, Python 3.10, MM-USED-Fallacy]
affiliation: "University of Groningen"
authors:
  - name: Hongxu Zhou
  - name: Hylke Westerdijk
  - name: Khondoker Ittehadul Islam
    me: true
links:
  paper: https://arxiv.org/pdf/2509.11127
  code: https://github.com/hongxuzhou/fallacy_detection
bibtex: |
  @misc{zhou2025joint,
    title         = {Joint Effects of Argumentation Theory, Audio Modality and Data Enrichment on {LLM}-Based Fallacy Classification},
    author        = {Zhou, Hongxu and Westerdijk, Hylke and Islam, Khondoker Ittehadul},
    year          = {2025},
    eprint        = {2509.11127},
    archivePrefix = {arXiv}
  }
---

## Overview

This study investigates how **context** and **emotional-tone metadata** influence the
reasoning and performance of a large language model on fallacy classification in
political debates.

## Data

**MM-USED-Fallacy**, a multimodal corpus derived from the Unfair Speeches in English
Debates (USED) dataset, containing transcripts and audio from U.S. presidential
debates.

## Experimental Design

- **Model:** Qwen3-8B.
- **Prompting strategies:** a baseline prompt focusing on the core argument, and two
  chain-of-thought frameworks grounded in argumentation theory: *Pragma-Dialectics*
  and the *Periodic Table of Arguments*.
- **Input conditions:** text only; text with surrounding dialogue context; and text
  with context and emotional-tone metadata derived from audio.

## Findings

- Theory-driven prompts can improve interpretability and, in some cases, accuracy.
- Adding context, and in particular emotional-tone metadata, often lowers performance.
- Emotional-tone metadata biases the model towards labelling statements as
  *Appeal to Emotion*, weakening logical reasoning.
- Simpler prompts focused on the core argument frequently outperform enriched inputs;
  the baseline prompt combined with Pragma-Dialectics achieves the highest overall
  accuracy.

## Conclusion

For logical-reasoning tasks such as fallacy classification, more input information
does not necessarily yield better performance.
