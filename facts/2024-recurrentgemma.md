---
title: "RecurrentGemma"
date: 2024-04-09
date_precision: day
lab: "Google DeepMind"
kind: model
open_weights: true
about_me: false
short: "Google DeepMind releases RecurrentGemma, an open-weights language model family using its hybrid Griffin architecture for lower-memory long-sequence inference."
specs:
  parameters: "2B, 9B"
  context: "8,192 tokens (pre-training)"
note: "Announced on April 9, 2024 alongside CodeGemma; its technical report (arXiv:2404.07839) was submitted on April 11, 2024, and the larger 9B variant followed later in 2024."
sources:
  - url: https://developers.googleblog.com/en/gemma-family-expands-with-models-tailored-for-developers-and-researchers/
    title: "Gemma Family Expands with Models Tailored for Developers and Researchers"
    primary: true
  - url: https://arxiv.org/abs/2404.07839
    title: "RecurrentGemma: Moving Past Transformers for Efficient Open Language Models"
    primary: true
  - url: https://huggingface.co/google/recurrentgemma-2b
    title: "google/recurrentgemma-2b on Hugging Face"
    primary: false
---

## What happened
On April 9, 2024, Google DeepMind introduced RecurrentGemma alongside CodeGemma, releasing open-weights pre-trained and instruction-tuned checkpoints in 2B and later 9B sizes. Unlike standard Transformer language models, which store a key-value cache that grows linearly with sequence length, RecurrentGemma uses Google's Griffin architecture—a hybrid of gated linear recurrences (compressing earlier context into a fixed-size state) and local sliding-window attention (attending closely over the most recent 2,048 tokens). Both variants were trained on 2 trillion tokens with an 8,192-token pre-training sequence length. Because memory stays bounded for long generations, Google reports higher throughput and larger batch sizes on memory-constrained hardware while matching similarly sized Gemma Transformer baselines.

## Why it matters
Shipping an open, non-Transformer hybrid architecture gave researchers a practical benchmark for testing constant-state alternatives to global self-attention.
