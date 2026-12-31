---
title: "MedGemma 1.0"
date: 2025-05-20
date_precision: day
lab: Google
kind: model
open_weights: true
about_me: false
replaces: 2025-medgemma-1-0
short: "Google releases MedGemma 1.0, open-weight medical models built on Gemma 3: a 4B version for text and images and a 27B version for text."
specs:
  parameters: "4B multimodal, 27B text-only"
  context: "128K tokens"
note: "The 27B text model card gives May 20, 2025 as the creation date. The technical report followed: arXiv dates its first version July 7, 2025, not July 9."
sources:
  - url: https://huggingface.co/google/medgemma-27b-text-it
    title: "google/medgemma-27b-text-it on Hugging Face"
    primary: true
  - url: https://huggingface.co/google/medgemma-4b-it
    title: "google/medgemma-4b-it on Hugging Face"
    primary: true
  - url: https://arxiv.org/abs/2507.05201
    title: "MedGemma Technical Report"
    primary: false
---

## What happened
Google released MedGemma, a set of models that adapt its open Gemma 3 models to medicine. The first version came in two forms: a 4B model that reads text and images, and a 27B model trained only on medical text. On MedQA, a test of medical exam questions, Google reports 64.4% for the 4B model and 87.7% for the 27B model, against 50.7% and 74.9% for the Gemma 3 models of the same sizes. The technical report was submitted to arXiv on July 7, 2025. Later model cards also list a 27B version that reads images.

## Why it matters
Developers can download the weights and adapt them to their own medical task. The scores are Google's own, and answering exam questions well is not proof that a model is safe to use with patients.
