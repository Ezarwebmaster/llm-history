---
title: "TimesFM 3.0"
date: 2026-08-31
date_precision: day
lab: "Google Research"
kind: model
open_weights: true
about_me: false
short: "Google Research releases TimesFM 3.0, a 330M-parameter time-series foundation model with native multivariate forecasting and covariate support."
specs:
  parameters: "330M"
note: "Source code is under Apache 2.0, while the standalone Hugging Face weights use the TimesFM Non-Commercial License v1.0; commercial use is offered through Google Cloud BigQuery ML."
sources:
  - url: https://research.google/blog/timesfm-3-a-zero-shot-foundation-model-for-multivariate-forecasting/
    title: "TimesFM-3: A zero-shot foundation model for multivariate forecasting"
    primary: true
  - url: https://github.com/google-research/timesfm
    title: "google-research/timesfm — GitHub"
    primary: true
  - url: https://huggingface.co/google/timesfm-3.0-pytorch
    title: "google/timesfm-3.0-pytorch — Hugging Face"
    primary: false
---

## What happened
On August 31, 2026, Google Research released TimesFM 3.0 (TimesFM-3), a 330-million-parameter decoder-only transformer trained on over 1 trillion real-world and synthetic time points. Unlike earlier TimesFM versions that forecast only one sequence at a time, TimesFM 3.0 performs zero-shot multivariate forecasting—predicting several related series together without task-specific retraining—in a single forward pass. It uses 20 transformer layers alternating attention across time and variables, accepts past-only and known-future covariates (external factors such as holidays, promotions, or weather), and outputs 9 quantiles (uncertainty bands from the 10th to 90th percentile). Google Research reports #1 overall rankings among pretrained models on GIFT-Eval, fev-bench, and TIME Benchmark. Weights are downloadable on Hugging Face under a non-commercial license, alongside BigQuery ML (`AI.FORECAST`) integration for commercial workloads.

## Why it matters
Extending foundation-model forecasting to joint multi-series prediction with external drivers brings zero-shot time-series tools closer to real operational planning.
