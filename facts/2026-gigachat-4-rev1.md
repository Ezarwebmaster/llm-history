---
title: "GigaChat 4"
date: 2026-11-26
date_precision: day
lab: Sber
kind: model
open_weights: true
about_me: false
replaces: 2026-gigachat-4
short: "Sber introduces GigaChat 4 in 708B and 37B sizes, with different licenses for their released weights."
specs:
  parameters: "708B total, 41B active"
  context: "1M tokens"
sources:
  - url: https://giga.chat/blog/en/posts/gigachat-4
    title: "GigaChat 4: Two Powerful Models, One Million Tokens, and New Agentic Capabilities"
    primary: true
  - url: https://huggingface.co/ai-sage/GigaChat4-708B-A41B
    title: "GigaChat 4 708B model card"
    primary: true
  - url: https://huggingface.co/ai-sage/GigaChat4-37B-A4B
    title: "GigaChat 4 37B model card"
    primary: true
---

## What happened

Sber introduced two GigaChat 4 models with context windows of up to one million tokens and selectable instant and reasoning modes. The flagship activates about 41 billion of its 708 billion parameters for each token, using selected expert networks rather than the whole model. Both combine recurrent layers that keep a running state with attention that selects earlier tokens. The 708B weights use MIT, while the 37B model card specifies a noncommercial license for individuals.

## Why it matters

The release provides downloadable models for long documents and tasks involving tools. The license distinction matters for reuse: the smaller model does not carry the flagship's MIT permission for commercial deployment.
