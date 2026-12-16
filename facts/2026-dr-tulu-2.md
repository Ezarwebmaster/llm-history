---
title: "DR Tulu 2"
date: 2026-12-01
date_precision: day
lab: "Allen Institute for AI (Ai2)"
kind: model
open_weights: true
about_me: false
short: "Ai2 releases DR Tulu 2 (DR-Tulu2-4B), an Apache 2.0 4B-parameter deep research agent trained by reinforcement learning in simulated search environments."
specs:
  parameters: "4B"
  context: "128K tokens"
sources:
  - url: https://allenai.org/blog/dr-tulu2
    title: "Introducing DR Tulu 2: An open deep research agent trained in diverse simulated environments"
    primary: true
  - url: https://huggingface.co/allenai/DR-Tulu2-4B
    title: "allenai/DR-Tulu2-4B on Hugging Face"
    primary: false
---

## What happened
On December 1, 2026, the Allen Institute for AI (Ai2) released DR Tulu 2 (`DR-Tulu2-4B`) under the Apache 2.0 license alongside its training code and datasets. Built directly on `Qwen3.5-4B` using reinforcement learning alone—without supervised fine-tuning or teacher distillation—the 4-billion-parameter agent supports a 128,000-token context window and up to 150 tool calls per rollout using snippet search and a web-terminal shell. To avoid slow, costly live search APIs during training, Ai2 created DR-Anything, a framework that pre-collects document corpora and runs local keyword-matching (BM25) retrievers across simulated web, finance, and science environments. Ai2 reports an average score of 49.3 across ten deep research benchmarks—9.7 points above Tongyi DeepResearch and within 0.9 points of `Qwen3.5-397B-A17B` (50.2).

## Why it matters
Training compact open agents in reproducible local search simulations cuts reinforcement learning infrastructure barriers while bringing multi-step research synthesis to small models.
