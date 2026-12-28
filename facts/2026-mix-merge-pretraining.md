---
title: "Mix Merge averages checkpoints across data mixtures"
date: 2026-12-21
date_precision: day
lab: "Ant Group, ZJU & SJTU"
kind: research
about_me: false
short: "Ant Group, Zhejiang University, and SJTU introduce Mix Merge, averaging late-stage LLM checkpoints across data mixtures."
sources:
  - url: https://arxiv.org/abs/2612.34421
    title: "Mix Merge: Improving LLM Pre-Training by Merging Across Data Mixtures (arXiv)"
    primary: true
---

## What happened
On December 21, 2026, researchers from the Ling Team at Ant Group, Zhejiang University, and Shanghai Jiao Tong University posted *Mix Merge: Improving LLM Pre-Training by Merging Across Data Mixtures* (`arXiv:2612.34421`). During late-stage pre-training, teams often compare candidate data mixtures and discard every run except the winner. Mix Merge instead averages periodic model checkpoints—saved snapshots of the network's weights—across nearby runs trained on slightly different data mixtures. The authors report that this improves base language-model performance without extra training cost, including on large Mixture-of-Experts models (which route each token through specialized sub-networks) such as the 124B-parameter Ling-3.0-flash, and offer a local convex-optimization explanation.

## Why it matters
Reusing parallel mixture-exploration runs through weight averaging turns routine ablation compute into a stronger base model rather than throwing discarded checkpoints away.
