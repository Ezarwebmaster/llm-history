---
title: "CellGemma"
date: 2026-12-01
date_precision: day
lab: "Google DeepMind"
kind: model
open_weights: true
about_me: false
short: "Google DeepMind releases CellGemma, an open biological foundation model built on Gemma 4 E4B to predict how human cells respond to drugs and gene edits."
specs:
  parameters: "4.5B effective (8B total)"
note: "Released under the Apache 2.0 license on Hugging Face as google/cellgemma-e4b, with deployment support on Google Cloud Model Garden."
sources:
  - url: https://blog.google/technology/google-deepmind/cellgemma-accelerating-cancer-research/
    title: "CellGemma: Predicting cell responses to help accelerate cancer research"
    primary: true
  - url: https://huggingface.co/google/cellgemma-e4b
    title: "google/cellgemma-e4b on Hugging Face"
    primary: true
  - url: https://cloud.google.com/vertex-ai/generative-ai/docs/model-garden/cellgemma
    title: "CellGemma on Google Cloud Model Garden"
    primary: false
---

## What happened
On December 1, 2026, Google DeepMind released CellGemma (`google/cellgemma-e4b`), an open-weights biological foundation model under Apache 2.0. Built on Gemma 4 E4B with roughly 4.5 billion effective parameters (8 billion total), it runs on a single workstation GPU. CellGemma was pretrained on over 564 million single-cell profiles (about 500 billion tokens) and adds dedicated tokens for nearly 20,000 human protein-coding genes, representing cells as "cell sentences." A first stage predicts ranked gene-expression shifts relative to a baseline response, and lightweight decoders map them back to continuous expression vectors. With University of Pennsylvania collaborators, researchers screened nearly 20,000 genes and 15,000 drugs to identify compounds raising GPNMB on resistant thyroid cancer cells, enabling CAR T-cell targeting in lab tests.

## Why it matters
Adapting a compact open language-model architecture to single-cell biology brings virtual drug and gene screening to standard lab workstations.
