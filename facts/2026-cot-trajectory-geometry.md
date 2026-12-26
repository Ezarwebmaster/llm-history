---
title: "Predicting Chain-of-Thought Correctness from Trajectory Geometry"
date: 2026-12-24
date_precision: day
lab: "Columbia University"
kind: research
about_me: false
short: "Columbia University researcher Arjun Balaji shows that the geometric path of a chain-of-thought trace in semantic space predicts answer correctness."
sources:
  - url: https://arxiv.org/abs/2612.40886
    title: "Predicting Chain-of-Thought Correctness from Trajectory Geometry (arXiv)"
    primary: true
---

## What happened
On December 24, 2026, Arjun Balaji of Columbia University posted "Predicting Chain-of-Thought Correctness from Trajectory Geometry" on arXiv. Across 2,800 chain-of-thought reasoning traces from five language models on three reasoning benchmarks—FOLIO, GSM8K, and PrOntoQA—the paper asks whether the path a reasoning trace travels through semantic embedding space predicts answer correctness beyond trace length alone. Extracting interpretable trajectory features (adjacent-step transition energy, path entropy, semantic drift, loopiness, discourse-graph spectra, and direction-sensitive drift), the predictor reached 0.754 balanced accuracy under problem-grouped cross-validation (95% confidence interval [0.735, 0.767]). That beat a length-only baseline (0.589), a mean-pooled sentence-embedding classifier (0.711), and a model-identity-only baseline (0.677). Ablations confirmed that predictive power relies on the sequential order of steps rather than sentence content alone.

## Why it matters
Trajectory geometry provides an interpretable, lightweight verifier signal for selective prediction, cross-model reranking, and early stopping on multi-step reasoning traces.
