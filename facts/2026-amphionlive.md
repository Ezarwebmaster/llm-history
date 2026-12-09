---
title: "AmphionLive"
date: 2026-12-08
date_precision: day
lab: "CUHK-Shenzhen & Amphion"
kind: research
about_me: false
short: "CUHK-Shenzhen and Amphion researchers release AmphionLive, an open-source full-duplex voice agent suite and 55.8k-hour two-channel dialogue corpus."
sources:
  - url: https://arxiv.org/abs/2612.13684
    title: "AmphionLive: An Open-Source Full-Duplex Voice Interaction Agent (arXiv:2612.13684)"
    primary: true
  - url: https://github.com/AmphionTeam/AmphionLive
    title: "AmphionTeam/AmphionLive on GitHub"
    primary: false
  - url: https://huggingface.co/datasets/AmphionLive/EmiliaDuplex
    title: "AmphionLive/EmiliaDuplex on Hugging Face"
    primary: false
note: "The arXiv abstract names the 1.7B, 4B, and 9B AmphionLive-1.0 models, while the paper body, GitHub repository, and Hugging Face release also include a 0.6B scaling checkpoint and a 2.2B Talker module."
---

## What happened
On December 8, 2026, researchers at The Chinese University of Hong Kong, Shenzhen and Amphion Technology released AmphionLive (`arXiv:2612.13684`), an open-source full-duplex voice agent—a spoken interface that listens and speaks simultaneously—alongside open weights, data, and an agent harness. Rather than pretraining on massive speech datasets from scratch, the AmphionLive-1.0 suite (0.6B to 9B parameters, adapted from Qwen3 and Xiaomi MiMo text models) uses single-node LoRA—lightweight low-rank adapter fine-tuning—to turn text models into spoken frontends making turn-taking, interruption, and tool-call decisions every 80 milliseconds while delegating longer tasks to an asynchronous backend agent. They also released EmiliaDuplex, 55,800 generated hours of two-channel dialogue across ten languages, which the authors describe as the first public corpus for interaction models with asynchronous delegation.

## Why it matters
Adapting standard text models into low-latency spoken frontends lowers the compute barrier to building interruptible voice agents that plug directly into coding and terminal tools.
