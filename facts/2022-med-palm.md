---
title: "Med-PaLM"
date: 2022-12-26
date_precision: day
lab: "Google"
kind: model
open_weights: false
about_me: false
specs:
  parameters: "540B"
short: "Google Research and DeepMind introduce Med-PaLM, an instruction-prompt-tuned medical variant of PaLM-540B evaluated on the MultiMedQA benchmark."
note: "arXiv:2212.13138 was submitted on December 26, 2022; the peer-reviewed paper appeared online in Nature on July 12, 2023 (Vol. 620, pp. 172-180)."
sources:
  - url: https://arxiv.org/abs/2212.13138
    title: "Large Language Models Encode Clinical Knowledge (arXiv)"
    primary: true
  - url: https://www.nature.com/articles/s41586-023-06291-2
    title: "Large language models encode clinical knowledge (Nature)"
    primary: false
---

## What happened
On December 26, 2022, Google Research and DeepMind researchers released "Large Language Models Encode Clinical Knowledge," introducing MultiMedQA—six existing medical question-answering datasets plus a new consumer-query set, HealthSearchQA—and Med-PaLM. Tested first, 540-billion-parameter PaLM and instruction-tuned Flan-PaLM reached 67.6% accuracy on MedQA (US Medical Licensing Examination-style questions), over 17 percentage points above prior published results. Because clinician reviews found safety and reasoning gaps in open-ended answers, the team applied instruction prompt tuning (steering the frozen model with a small set of clinician-written examples) to build Med-PaLM. On scientific consensus for long-form consumer answers, clinician ratings rose from 61.9% for Flan-PaLM to 92.6% for Med-PaLM—close to 92.9% for human clinicians—though Med-PaLM still trailed clinicians on other axes.

## Why it matters
Med-PaLM showed that lightweight domain alignment and structured clinical evaluation are essential when adapting general language models for healthcare questions.
