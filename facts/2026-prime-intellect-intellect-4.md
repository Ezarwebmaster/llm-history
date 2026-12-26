---
title: "INTELLECT-4"
date: 2026-12-18
date_precision: day
lab: "Prime Intellect"
kind: model
open_weights: true
about_me: false
specs:
  parameters: "284B total, 13B active"
  context: "1M tokens"
short: "Prime Intellect releases INTELLECT-4, an MIT-licensed 284B MoE recursive language model trained with asynchronous RL for long-horizon agentic work."
note: "Prime Intellect announced INTELLECT-4 on December 18, 2026, and posted the technical report (arXiv:2612.35428) on December 21, 2026."
sources:
  - url: https://www.primeintellect.ai/blog/intellect-4
    title: "INTELLECT-4 — Prime Intellect"
    primary: true
  - url: https://arxiv.org/abs/2612.35428
    title: "INTELLECT-4 (arXiv)"
    primary: false
  - url: https://huggingface.co/PrimeIntellect/INTELLECT-4
    title: "PrimeIntellect/INTELLECT-4 — Hugging Face"
    primary: false
---

## What happened
On December 18, 2026, Prime Intellect released INTELLECT-4, an MIT-licensed Mixture-of-Experts model (activating 13B of its 284B parameters per token) with a 1M-token text context window, post-trained from DeepSeek-V4-Flash-Base. Co-trained with the open-source Prime Agent harness, it operates as a Recursive Language Model: it writes and runs Python in a persistent kernel, calls tools from code, compresses its own working context on long tasks, and delegates subtasks to sub-agents. Prime Intellect trained it with Model Factory and `prime-rl` over 1,130 asynchronous reinforcement-learning steps across 456 NVIDIA B200 GPUs for 9.5 days (exceeding 5 million rollouts). The company reports 68.3% on text-only HLE-Diamond, 64.3% on APEX-Agents 1.1, and 74.5% on AutomationBench v1.0.6.

## Why it matters
Open-sourcing the weights alongside the RL infrastructure and agent harness shows how long-horizon recursive agent loops can be co-trained end to end.
