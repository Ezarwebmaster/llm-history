---
title: "VaultGemma 1B"
date: 2025-09-12
date_precision: day
lab: Google
kind: model
open_weights: true
about_me: false
specs:
  parameters: "1B"
  context: "1,024 tokens"
short: "Google Research and DeepMind release VaultGemma 1B, an open-weight Gemma model pretrained from scratch with sequence-level differential privacy."
note: "Announced September 12, 2025 on the Google Research Blog alongside Hugging Face weights; technical report arXiv:2510.15001 was submitted October 15, 2025 (the step instruction listed 2025-10-15)."
sources:
  - url: https://research.google/blog/vaultgemma-the-worlds-most-capable-differentially-private-llm/
    title: "VaultGemma: The world's most capable differentially private LLM (Google Research Blog)"
    primary: true
  - url: https://arxiv.org/abs/2510.15001
    title: "VaultGemma: A Differentially Private Gemma Model (arXiv)"
    primary: true
  - url: https://huggingface.co/google/vaultgemma-1b
    title: "google/vaultgemma-1b on Hugging Face"
    primary: true
---

## What happened
On September 12, 2025, Google Research and Google DeepMind released VaultGemma 1B, an open-weight 1-billion-parameter model based on the Gemma 2 architecture and pretrained from scratch with differentially private stochastic gradient descent (DP-SGD), a training method that clips gradients and adds calibrated noise so individual training sequences cannot be memorized. Detailed in arXiv:2510.15001 (submitted October 15, 2025), the model uses a 1,024-token sequence length on the Gemma 2 pretraining mixture to satisfy a sequence-level privacy bound of ε ≤ 2.0 and δ ≤ 1.1 × 10⁻¹⁰. Google reported zero detectable verbatim memorization on 50-token prefix tests and benchmark utility on HellaSwag, PIQA, and BoolQ roughly matching non-private GPT-2–era models.

## Why it matters
VaultGemma showed that mathematical differential privacy can scale to billion-parameter open language models while quantifying the accuracy trade-off against non-private pretraining.
