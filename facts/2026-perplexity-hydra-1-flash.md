---
title: "Perplexity Hydra 1 Flash"
date: 2026-12-16
date_precision: day
lab: "Perplexity"
kind: model
open_weights: true
about_me: false
specs:
  parameters: "321B total"
  context: "1M tokens"
short: "Perplexity releases Hydra 1 Flash, an MIT-licensed 321B-parameter MoE model trained with asynchronous multi-agent RL for live web research."
sources:
  - url: https://www.perplexity.ai/hub/blog/hydra-multi-agent-rl-for-research
    title: "Hydra: Scaling multi-agent reinforcement learning for research (Perplexity)"
    primary: true
  - url: https://huggingface.co/perplexity-ai/hydra-1-flash
    title: "perplexity-ai/hydra-1-flash (Hugging Face)"
    primary: false
---

## What happened
On December 16, 2026, Perplexity released Hydra 1 Flash (`perplexity-ai/hydra-1-flash`), an open-weight research model under the MIT license, alongside an open-source Rust harness and CLI. Built atop Z.ai's 321-billion-parameter GLM-5.3-Flash Mixture-of-Experts architecture (routing each token to 8 of 288 specialized sub-networks), it was post-trained via asynchronous multi-agent reinforcement learning across 1,000 NVIDIA GB300 GPUs using low-rank adapters. During training, identical peer agents searched the web, ran code in JavaScript sandboxes, and coordinated over a shared message board without supervised communication templates. Perplexity reported gains on WANDR, DSQA-300, and BrowseComp-300 as team sizes scaled, and noted that independent Vals AI evaluations placed a single Hydra agent first among open-weight models on Legal Research Bench v2.

## Why it matters
Hydra 1 Flash showed that reinforcement learning across shared workspaces can teach open-weight models to divide research and avoid duplicate searches autonomously.
