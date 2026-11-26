---
title: "Evaluating VLMs on Multimodal Aristotelian Persuasion Tasks"
order: 3
thumbnail: /assets/img/projects/vlm-persuasion.svg
summary: >-
  A zero-shot evaluation of Qwen2-VL and Qwen3-VL on detecting Aristotle's three modes
  of persuasion (logos, ethos, pathos) in image–tweet pairs from the ImageArg dataset.
topics: [Vision-Language Models, Argument Mining, Persuasion, Zero-shot Evaluation]
stack: [Qwen2-VL-7B, Qwen3-VL-8B, ImageArg, NVIDIA A100]
context: "Seminar: Argumentation Mining (Dr. Olga Petukhova), Saarland University, 2026"
authors:
  - name: Khondoker Ittehadul Islam
    me: true
links:
  paper: https://arxiv.org/abs/2608.01238
  code: https://github.com/KhondokerIslam/ArgMin
  report: /assets/reports/Arg_Min_Report.pdf
bibtex: |
  @misc{islam2026evaluating,
    title         = {Evaluating VLMs on Multimodal Aristotelian Persuasion Tasks},
    author        = {Islam, Khondoker Ittehadul},
    year          = {2026},
    eprint        = {2608.01238},
    archivePrefix = {arXiv},
    primaryClass  = {cs.CL}
  }
---

## Overview

Vision-Language Models (VLMs) perform strongly on many benchmarks but remain
under-evaluated on complex reasoning tasks. This project examines how current VLMs
handle the detection of Aristotle's three **modes of persuasion**: *logos* (reasoning),
*ethos* (credibility) and *pathos* (emotion). Because these modes overlap, a single
argument may employ one, two or all three, which makes the task difficult for both
annotators and models.

## Data

- **ImageArg**: a multimodal corpus of tweets on gun control paired with images.
- Of 1,003 initial instances, 259 are suitable for persuasion-mode detection.
- Inter-annotator agreement (Krippendorff's &alpha;) is moderate: logos 55.3,
  pathos 51.0, ethos 57.8.

## Setup

- **Models:** Qwen2-VL-7B-Instruct and Qwen3-VL-8B-Instruct.
- **Prompting:** zero-shot, using the ImageArg coding manual and annotation
  instructions as the prompt.
- **Baselines:** the best-performing ImageArg model per task.
- **Metrics:** precision, recall and F1 per persuasion mode.

## Results

| Mode | Model | Precision | Recall | F1 |
|---|---|---|---|---|
| Logos  | Baseline | 0.405 | 1.000 | 0.575 |
| Logos  | Qwen2-VL | 0.596 | 0.885 | **0.709** |
| Logos  | Qwen3-VL | 0.633 | 0.813 | **0.709** |
| Pathos | Baseline | 0.554 | 1.000 | 0.712 |
| Pathos | Qwen2-VL | 0.568 | 0.969 | **0.714** |
| Pathos | Qwen3-VL | 0.538 | 1.000 | 0.696 |
| Ethos  | Baseline | 0.168 | 0.817 | 0.272 |
| Ethos  | Qwen2-VL | 0.195 | 0.550 | 0.277 |
| Ethos  | Qwen3-VL | 0.236 | 0.875 | **0.365** |

## Findings

- Gains are uneven across sub-tasks. The largest improvement is on **logos**, driven
  by a marked increase in precision over the baseline.
- On **pathos**, both models remain close to the baseline.
- **Ethos** is the most difficult mode; scores stay low overall, which parallels the
  bias observed during human annotation.

## Limitations

Only the Qwen family was evaluated, and only in a zero-shot setting. An *n*-shot setup
would allow a fairer comparison with baselines trained on considerably more data.
