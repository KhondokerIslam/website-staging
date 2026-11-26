---
title: "Autoregressive vs. Character Diffusion Language Models on OOV Text"
order: 1
thumbnail: /assets/img/projects/arlm-vs-dlm.svg
summary: >-
  A controlled comparison of an autoregressive character-level language model and a
  discrete character diffusion model on offensive-language identification, measuring
  robustness to noisy and out-of-vocabulary (OOV) text.
topics: [Diffusion LMs, Robustness, OOV / Noisy Text, Offensive Language Detection]
stack: [Python, PyTorch, nanoGPT, Jupyter, OLID]
authors:
  - name: Khondoker Ittehadul Islam
    me: true
links:
  code: https://github.com/KhondokerIslam/arlm-vs-dlm-on-oov
---

## Overview

Language models often degrade on noisy or out-of-vocabulary (OOV) input. This project
compares two generative paradigms on that problem: an **AutoRegressive Language Model
(ARLM)** built on nanoGPT, and a **Discrete Character Diffusion Model (DLM)**. Both
models are adapted to a downstream classification task and evaluated on raw and
spelling-corrected versions of the same test data.

## Task and Data

- **Task:** offensive-language identification, SemEval-2019 Task 6, Subtask A.
- **Dataset:** Offensive Language Identification Dataset (OLID), with labels
  `OFF` (offensive) and `NOT` (non-offensive).
- **Test conditions:** `base` (raw text) and `processed` (spelling-corrected text).

## Method

1. A character-level base corpus is prepared and used to pre-train both models.
2. The ARLM is trained with nanoGPT; the DLM is trained with a discrete diffusion
   objective based on an iterative corrupt-and-reconstruct strategy.
3. Each model is fine-tuned and evaluated on both test conditions, giving four
   configurations (model &times; test set).

## Results

F1 scores as reported in the repository (%).

| Model | OFF F1 (raw) | OFF F1 (processed) | Avg. F1 (raw) | Avg. F1 (processed) |
|---|---|---|---|---|
| ARLM | 20.84 | 23.80 | **46.65** | **48.10** |
| DLM  | **23.42** | **23.84** | 46.56 | 47.57 |

## Findings

- On raw text, the DLM obtains a higher F1 on the minority `OFF` class than the ARLM,
  consistent with greater robustness to noise and OOV tokens.
- After spelling correction, the two models perform similarly on the `OFF` class.
- Averaged across both classes, the models are comparable, with the ARLM marginally
  ahead.
