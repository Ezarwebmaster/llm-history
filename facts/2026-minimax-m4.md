---
title: "MiniMax M4"
date: 2026-12-03
date_precision: day
lab: MiniMax
kind: model
about_me: false
short: "MiniMax launches MiniMax M4, a 2.74-trillion-parameter multimodal Mixture-of-Experts model with a 1M-token window and SSD-offloaded sparse attention."
specs:
  parameters: "2.74T total (66B active)"
  context: "1M tokens"
sources:
  - url: https://github.com/MiniMax-AI/MiniMax-M4
    title: "MiniMax-AI/MiniMax-M4 (GitHub)"
    primary: true
---

## What happened
On December 3, 2026, MiniMax launched MiniMax M4 (`MiniMax-M4`), a natively multimodal Mixture-of-Experts model—routing each token through specialized sub-networks to activate 66 billion of its 2.74 trillion parameters—with a 1-million-token context window. Every layer uses MiniMax Sparse Attention 2 (MSA2), where a lightweight index scores 16-token blocks so exact attention runs only on selected subsets, paired with MFlashKV, which asynchronously shifts cached conversation states to solid-state drives. MiniMax says it trained 28 domain-specific reinforcement learning experts and merged them using Multi-Teacher On-Policy Distillation, where specialist models guide a unified student on its own outputs. At launch, M4 is live via MiniMax's API and MiniMax Code, with open weights announced to follow.

## Why it matters
Co-designing sparse attention with SSD cache offloading lets trillion-parameter reasoning models run across diverse accelerators without relying solely on scarce high-bandwidth memory.
