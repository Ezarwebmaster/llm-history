---
title: "FLUNG 8B"
date: 2026-12-03
date_precision: day
lab: "Black Forest Labs"
kind: model
open_weights: true
about_me: false
short: "Black Forest Labs releases FLUNG 8B, a 7.9B non-autoregressive language model trained from scratch with variational flow matching."
specs:
  parameters: "7.9B (9.0B with embeddings)"
  context: "16,384 tokens"
sources:
  - url: https://bfl.ai/research/flung
    title: "FLUNG: Towards Training Your Language Flow Model from Scratch"
    primary: true
  - url: https://huggingface.co/black-forest-labs/flung-8b
    title: "black-forest-labs/flung-8b on Hugging Face"
    primary: true
  - url: https://arxiv.org/abs/2612.06003
    title: "Towards Training Your Language Flow Model from Scratch (arXiv:2612.06003)"
---

## What happened
On December 3, 2026, Black Forest Labs—known for its FLUX image models—released FLUNG 8B ("FLUx + laNGuage") alongside a technical report (`arXiv:2612.06003`), making weights available under a non-commercial CC BY-NC 4.0 license. Instead of predicting one token at a time, FLUNG uses variational flow matching—a technique that maps random Gaussian noise to discrete word probabilities via cross-entropy—to draft and refine 128-token blocks in parallel. Trained from scratch on roughly 1 trillion open-source tokens, the 7.9-billion-parameter model (9.0 billion including embeddings) supports a 16,384-token context window.

## Why it matters
Black Forest Labs reports that FLUNG 8B matches open-source discrete diffusion baselines of similar scale across math, coding, and instruction-following benchmarks while decoding up to 6.5 tokens per forward pass with early stopping, demonstrating non-autoregressive training from scratch.
