---
title: "HyperCLOVA X 8B Omni"
date: 2025-12-29
date_precision: day
lab: "NAVER Cloud"
kind: model
open_weights: true
about_me: false
short: "NAVER Cloud releases HyperCLOVA X 8B Omni, an open-weight omnimodal model that understands and generates text, images, and audio in one framework."
specs:
  parameters: "8B backbone"
  context: "32K tokens"
sources:
  - url: https://huggingface.co/naver-hyperclovax/HyperCLOVAX-SEED-Omni-8B
    title: "naver-hyperclovax/HyperCLOVAX-SEED-Omni-8B on Hugging Face"
    primary: true
  - url: https://arxiv.org/abs/2601.01792
    title: "HyperCLOVA X 8B Omni"
    primary: true
note: "NAVER Cloud unveiled and released the open-weight model on December 29, 2025, and posted the accompanying arXiv technical report on January 5, 2026; we use the December 29, 2025 release date."
---

## What happened
On December 29, 2025, NAVER Cloud released HyperCLOVA X 8B Omni (hosted on Hugging Face as HyperCLOVAX-SEED-Omni-8B under the HyperCLOVA X SEED license), followed by its technical report on January 5, 2026. Built on an 8-billion-parameter dense autoregressive Transformer (a model predicting one token at a time) with 36 layers and a 32K-token context window, it handles text, image, video, and audio inputs while generating text, images, and speech within one shared interface. Instead of chaining separate single-modality tools, it combines vision and audio encoders with modality-specific decoders, alongside the OmniServe multi-GPU serving framework.

## Why it matters
NAVER Cloud calls it South Korea's first native any-to-any omnimodal foundation model, demonstrating that unified multimodal understanding and generation can run on a compact open-weight 8B backbone.
