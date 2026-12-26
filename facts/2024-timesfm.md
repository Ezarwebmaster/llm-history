---
title: "TimesFM"
date: 2024-05-01
date_precision: month
lab: "Google Research"
kind: model
open_weights: true
about_me: false
specs:
  parameters: "200M"
short: "Google Research open-sources TimesFM, a 200M-parameter decoder-only foundation model pretrained on 100 billion time points for zero-shot forecasting."
note: "The preprint (arXiv:2310.10688) was submitted on October 14, 2023, the Google Research blog post appeared on February 2, 2024, and the open-weight 200M checkpoint (timesfm-1.0-200m) was released in May 2024 alongside ICML 2024 acceptance."
sources:
  - url: https://research.google/blog/a-decoder-only-foundation-model-for-time-series-forecasting/
    title: "A decoder-only foundation model for time-series forecasting (Google Research Blog)"
    primary: true
  - url: https://huggingface.co/google/timesfm-1.0-200m
    title: "google/timesfm-1.0-200m (Hugging Face)"
    primary: true
  - url: https://arxiv.org/abs/2310.10688
    title: "A decoder-only foundation model for time-series forecasting (arXiv)"
    primary: false
  - url: https://github.com/google-research/timesfm
    title: "google-research/timesfm (GitHub)"
    primary: false
---

## What happened
In May 2024, Google Research publicly released the code and Apache 2.0 weights for TimesFM (`timesfm-1.0-200m`), a 200-million-parameter foundation model for single-series forecasting described in an ICML 2024 paper by Abhimanyu Das, Weihao Kong, Rajat Sen, and Yichen Zhou. Modeled on decoder-only language transformers, TimesFM groups consecutive numbers into fixed-size patches—treating each 32-point slice as an input token and forecasting 128-point output chunks across histories up to 512 time points using 20 transformer layers. Pretrained on 100 billion real-world and synthetic time points, including Google Trends and Wikipedia pageviews, Google Research reported that TimesFM achieved zero-shot accuracy—forecasting unseen series without retraining—approaching supervised models trained specifically on individual public benchmarks.

## Why it matters
TimesFM showed that language-model pretraining and patched decoder transformers transfer beyond text to general-purpose numerical forecasting across domains and time scales.
