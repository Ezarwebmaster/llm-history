---
title: "Tencent Hy4.1 flash"
date: 2026-12-24
date_precision: day
lab: "Tencent"
kind: model
open_weights: true
about_me: false
short: "Tencent releases Hy4.1 flash, an open-weight 220B multimodal Mixture-of-Experts model activating 12B parameters per token with a 1M context window."
specs:
  parameters: "220B total, 12B active"
  context: "1M tokens"
sources:
  - url: https://huggingface.co/tencent/Hy4.1-flash
    title: "tencent/Hy4.1-flash (Hugging Face)"
    primary: true
  - url: https://github.com/Tencent-Hunyuan/Hy4.1-flash
    title: "Tencent-Hunyuan/Hy4.1-flash (GitHub)"
---

## What happened
On December 24, 2026, Tencent published open weights for Hy4.1 flash (and an INT4 quantized variant) under the Tencent Hy License on Hugging Face, ModelScope, and AtomGit. The model accepts text and images, outputs text, and supports a 1,048,576-token context window. Tencent describes it as a 220B-parameter Mixture-of-Experts model—routing each token through 16 of 512 specialized sub-networks plus one shared expert—that activates 12B parameters per token (11.3B text, 0.43B vision). Compared with Hy4, it interleaves sparse attention with sliding-window attention (which limits each token to a local window), routes experts in a compressed latent space, adds 63.5B learned two- and three-word lookup embeddings (Engram), and embeds a 0.85B draft model (DFly2.1) for speculative decoding (drafting tokens for fast verification).

## Why it matters
Combining low active parameter counts, hash-table n-gram lookups, and built-in speculative decoding shows how open-weight labs optimize long-context multimodal models for lower inference cost.
