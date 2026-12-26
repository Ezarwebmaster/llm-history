---
title: "GShard"
date: 2020-06-30
date_precision: day
lab: Google
kind: model
about_me: false
specs:
  parameters: "600B+"
short: "Google introduces GShard, pairing sparse Mixture-of-Experts routing with automatic XLA sharding to scale a translation Transformer beyond 600B parameters."
sources:
  - url: https://arxiv.org/abs/2006.16668
    title: "GShard: Scaling Giant Models with Conditional Computation and Automatic Sharding (arXiv)"
    primary: true
---

## What happened
On June 30, 2020, Google researchers Dmitry Lepikhin, HyoukJoong Lee, Noam Shazeer, and colleagues posted GShard on arXiv (later accepted at ICLR 2021). GShard combined Sparsely-Gated Mixture-of-Experts (MoE)—a conditional computation design where a learned top-2 router activates only two sub-networks per token alongside an auxiliary load-balancing loss—with lightweight sharding annotations and extensions to Google's XLA (Accelerated Linear Algebra) compiler for automatic SPMD (Single Program, Multiple Data) parallelism. Using GShard, the team scaled a multilingual neural machine translation Transformer beyond 600 billion parameters across 100 languages to English. The authors reported training the 600B model in four days on 2,048 TPU v3 cores while achieving substantially higher BLEU translation scores than prior dense baselines.

## Why it matters
GShard proved that sparse MoE Transformers and compiler-driven automatic sharding could scale language models into the hundreds of billions of parameters without proportional compute growth.
