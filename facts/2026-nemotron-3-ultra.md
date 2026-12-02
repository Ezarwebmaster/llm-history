---
title: "NVIDIA Nemotron 3 Ultra"
date: 2026-06-04
date_precision: day
lab: "NVIDIA"
kind: model
open_weights: true
about_me: false
short: "NVIDIA releases Nemotron 3 Ultra, a 550-billion-parameter open-weights model built to plan and reason inside long-running AI agents."
specs:
  parameters: "550B total (55B active)"
  context: "1M tokens"
sources:
  - url: https://developer.nvidia.com/blog/nvidia-nemotron-3-ultra-powers-faster-more-efficient-reasoning-for-long-running-agents/
    title: "NVIDIA Nemotron 3 Ultra Powers Faster, More Efficient Reasoning for Long-Running Agents"
    primary: true
  - url: https://huggingface.co/nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-Base-BF16
    title: "nvidia/NVIDIA-Nemotron-3-Ultra-550B-A55B-Base-BF16 on Hugging Face"
    primary: true
---

## What happened
On June 4, 2026, NVIDIA released Nemotron 3 Ultra with open weights on Hugging Face under the OpenMDW-1.1 license, and on build.nvidia.com. It is a mixture-of-experts model: only 55 billion of its 550 billion parameters work on each token. It mixes Mamba layers, which handle long text cheaply, with transformer layers for precise recall, and reads up to 1 million tokens. NVIDIA also published training data and recipes, including 212 billion new pre-training tokens and 10 million new fine-tuning samples. It reports 54% on Terminal-Bench 2.0 and 95% on RULER at 1 million tokens, while its own table shows GLM 5.1, Kimi K2.6 and Qwen3.5 ahead on some benchmarks.

## Why it matters
NVIDIA pitches Ultra as the planner in agent systems where smaller models do routine work, and it shared the data behind the model, not only the weights.
