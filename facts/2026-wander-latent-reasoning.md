---
title: "HKUST (GZ) proposes Wander to stabilize latent reasoning"
date: 2026-12-07
date_precision: day
lab: HKUST (Guangzhou)
kind: research
about_me: false
short: "Researchers at HKUST (Guangzhou) introduce Wander, a geometric regularizer that keeps continuous latent-space reasoning states from drifting."
sources:
  - url: https://arxiv.org/abs/2612.10208
    title: "Wander, Don't Drift: Controlling Radial Excess in Latent Reasoning (arXiv)"
    primary: true
---

## What happened
On December 7, 2026, Yuwen Hao, Jindong Li, Peiyang Shi, Jinchang Zhu, and Menglin Yang at HKUST (Guangzhou) posted "Wander, Don't Drift: Controlling Radial Excess in Latent Reasoning" (arXiv:2612.10208). Implicit reasoning models think inside continuous hidden states rather than emitting visible words, saving tokens but often drifting as latent steps grow. The authors introduce Wander, a geometric regularizer—a penalty added during training—that treats latent states as a trajectory and applies a hinge-style trust region around their centroid (average point). States inside the boundary face no penalty, preserving exploration, while outliers beyond it are pulled back. Across arithmetic benchmarks including GSM8K and SVAMP, Wander improved stability and accuracy with zero decoding overhead.

## Why it matters
Simple geometric bounds offer a zero-overhead way to keep longer continuous latent reasoning chains stable enough to scale.
