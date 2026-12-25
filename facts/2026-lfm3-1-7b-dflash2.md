---
title: "LFM3-1.7B-DFlash2"
date: 2026-12-21
date_precision: day
lab: "Liquid AI"
kind: model
open_weights: true
about_me: false
short: "Liquid AI releases LFM3-1.7B-DFlash2, an open-weight draft model that speeds up LFM3-1.7B text generation on phones and laptops."
specs:
  parameters: "338.8M"
sources:
  - url: https://huggingface.co/LiquidAI/LFM3-1.7B-DFlash2
    title: "LiquidAI/LFM3-1.7B-DFlash2 on Hugging Face"
    primary: true
  - url: https://www.liquid.ai/blog/lfm3-dflash2
    title: "LFM3-DFlash2: Hardware-Aware Draft Trees for Edge Devices"
---

## What happened
On December 21, 2026, Liquid AI released LFM3-1.7B-DFlash2, a 338.8-million-parameter open-weight draft model that speeds up its 4-bit LFM3-1.7B text model using speculative decoding, where a smaller model guesses upcoming tokens so the main model can verify several in a single pass. Instead of guessing one linear sequence, DFlash2 proposes a branching candidate tree sized to each chip's balance of memory bandwidth and compute, such as a 15-token draft block on Apple Silicon. Liquid AI reports that the drafter preserves LFM3-1.7B's exact output probabilities while reaching up to 178 tokens per second on a Samsung Galaxy S26 Ultra and 1,353 tokens per second on an Apple M5 Max.

## Why it matters
Matching speculative draft trees to mobile and laptop hardware helps small local language models run at interactive speeds on personal devices without altering output quality.
