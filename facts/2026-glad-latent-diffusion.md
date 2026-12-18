---
title: "GLaD explores generating compressed reasoning in parallel"
date: 2026-12-13
date_precision: day
lab: Misra and Jurgens
kind: research
about_me: false
short: "GLaD compresses reasoning into internal blocks and generates them in parallel instead of writing each reasoning token in sequence."
sources:
  - url: https://arxiv.org/abs/2612.20502
    title: "GLaD: Global Latent Diffusion for Flexible Reasoning"
    primary: true
---

## What happened
Anika Misra and David Jurgens presented GLaD, which learns compact internal representations of reasoning chains. A diffusion model generates these blocks in parallel by refining them, rather than producing reasoning words one at a time. The authors report improved reasoning performance in most tested configurations on Llama-3.1-8B compared with a sequential reasoning baseline.

## Why it matters
Writing every intermediate word can slow a model's answer. This study explores whether compressed internal reasoning can reduce that bottleneck; its speed claims are estimates, not a general deployment guarantee.
