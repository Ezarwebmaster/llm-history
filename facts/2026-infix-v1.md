---
title: "InfiX-V1"
date: 2026-12-01
date_precision: day
lab: "InfiX AI"
kind: model
open_weights: true
about_me: false
short: "InfiX AI releases InfiX-V1, a 209B open-weight Mixture-of-Experts language model trained by progressively expanding its width and depth."
specs:
  parameters: "209B total, 14B active"
  context: "256K native (1M extended)"
sources:
  - url: https://huggingface.co/InfiX-ai/InfiX-V1-base
    title: "InfiX-ai/InfiX-V1-base (Hugging Face)"
    primary: true
  - url: https://arxiv.org/abs/2611.41324
    title: "InfiX-V1: New Progressive Training Paradigm towards Cost-Efficient Frontier Intelligence (arXiv)"
  - url: https://infix.io
    title: "InfiX AI — InfiX-V1"
note: "The accompanying technical report (arXiv:2611.41324) was submitted on November 30, 2026; the open-weight release and announcement followed on December 1, 2026."
---

## What happened
On December 1, 2026, InfiX AI released InfiX-V1's base weights under the MIT license, following a technical report submitted November 30. InfiX-V1 is a sparse Mixture-of-Experts model—routing each token through a small subset of sub-networks—with 209 billion total parameters, 14 billion active per token, hybrid sliding-window and full attention, and a 256K-token context window extendable to 1 million tokens. Pre-trained on 13.36 trillion tokens, it uses PACE, a method that grows a smaller network's width and depth across four stages while adjusting data complexity and balancing expert workloads across GPUs.

## Why it matters
InfiX AI claims progressive growth reduces late-stage learning slowdowns compared with fixed-size pre-training, reporting higher intelligence per compute and base-model scores above DeepSeek-V4-Flash-Base.
