---
title: "Aleph Alpha Bienenelfe-Mini"
date: 2026-12-12
date_precision: day
lab: "Aleph Alpha"
kind: model
open_weights: true
about_me: false
short: "Aleph Alpha releases Bienenelfe-Mini, an Apache 2.0 English–German sparse MoE reasoning model with 11.9B total and 0.65B active parameters."
specs:
  parameters: "11.9B total (0.65B active)"
  context: "262K tokens native (1M extrapolated)"
sources:
  - url: https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini
    title: "Aleph-Alpha/Bienenelfe-Mini on Hugging Face"
    primary: true
  - url: https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini-Base
    title: "Aleph-Alpha/Bienenelfe-Mini-Base on Hugging Face"
    primary: false
  - url: https://huggingface.co/Aleph-Alpha/Bienenelfe-Mini-SFT
    title: "Aleph-Alpha/Bienenelfe-Mini-SFT on Hugging Face"
    primary: false
---

## What happened
On December 12, 2026, German AI company Aleph Alpha released Bienenelfe-Mini on Hugging Face under the Apache 2.0 license. Built as an English–German reasoning research model, it uses a sparse Mixture-of-Experts architecture—routing each token through a small subset of specialized sub-networks so only 0.65 billion of its 11.9 billion parameters are active at once—across 50 layers with 384 routed experts (6 selected per token) plus 1 shared expert, mixing local sliding-window and full attention in a 4:1 ratio. It supports a 262,144-token native context window (extrapolated up to 1,048,576 tokens) and a 128,000-token vocabulary. Alongside the final reasoning and tool-calling release, Aleph Alpha published Base and supervised fine-tuned (SFT) checkpoints.

## Why it matters
Releasing ultra-sparse, multi-stage bilingual training checkpoints under a permissive license gives researchers an inspectable single-GPU testbed for studying modern Mixture-of-Experts reasoning pipelines.
