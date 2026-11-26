---
title: "Improving OCR for Historical Texts of Multiple Languages"
order: 5
thumbnail: /assets/img/projects/historical-ocr.svg
summary: >-
  Three OCR and document-layout-analysis pipelines for Dead Sea Scrolls Hebrew
  fragments, 16th–18th-century meeting resolutions, and modern English handwriting.
topics: [OCR, Handwritten Text Recognition, Document Layout Analysis, Historical Documents]
stack: [Kraken, TrOCR, DeepLabV3+, CRNN (BiLSTM), ResNet34, CTC]
authors:
  - name: Hylke Westerdijk
  - name: Ben Blankenborg
  - name: Khondoker Ittehadul Islam
    me: true
links:
  paper: https://arxiv.org/pdf/2508.10356
bibtex: |
  @misc{westerdijk2025improving,
    title         = {Improving OCR for Historical Texts of Multiple Languages},
    author        = {Westerdijk, Hylke and Blankenborg, Ben and Islam, Khondoker Ittehadul},
    year          = {2025},
    eprint        = {2508.10356},
    archivePrefix = {arXiv},
    primaryClass  = {cs.CV}
  }
---

## Overview

This report describes methods for three optical character recognition (OCR) and
document layout analysis tasks that span different scripts, periods and levels of
degradation.

## Tasks and Methods

| Task | Material | Approach |
|---|---|---|
| 1 | Dead Sea Scrolls (Hebrew fragments) | Data expansion through augmentation; character recognition with Kraken and TrOCR |
| 2 | 16th–18th-century meeting resolutions | DeepLabV3+ for semantic segmentation, combined with a BiLSTM-based CRNN and confidence-based pseudo-labelling |
| 3 | Modern English handwriting | CRNN with a ResNet34 encoder, trained with CTC loss |

## Summary

The three pipelines address character recognition on fragmentary ancient material,
layout-aware line recognition on early-modern archival documents, and handwritten
text recognition on contemporary data. The report concludes with key insights and
directions for future research.
