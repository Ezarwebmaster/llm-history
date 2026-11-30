---
title: "Reka Edge"
date: 2026-03-11
date_precision: day
lab: "Reka"
kind: model
open_weights: true
about_me: false
short: "Reka releases Reka Edge, a 7-billion-parameter open-weight vision-language model built for low-latency image, video, and physical AI workloads."
specs:
  parameters: "7B (6.4B backbone, 657M vision)"
  context: "16K tokens"
sources:
  - url: https://huggingface.co/RekaAI/reka-edge-2603
    title: "RekaAI/reka-edge-2603 on Hugging Face"
    primary: true
  - url: https://reka.ai/news/reka-edge
    title: "Reka Edge: Frontier-Level Edge Intelligence for Physical AI"
    primary: true
---

## What happened
On March 11, 2026, Reka released Reka Edge (published on Hugging Face as `reka-edge-2603` under the Reka Edge Business Source License alongside API access). Trained from scratch, the 7-billion-parameter multimodal model pairs a 657-million-parameter ConvNeXt V2 convolutional vision encoder with a 6.4-billion-parameter language Transformer backbone and a 16,384-token context window. To lower memory use and latency on streaming video and high-resolution images, the visual encoder compresses each image tile into 64 tokens. The model supports multi-image and video reasoning, bounding-box object localization (`Detect: {expression}`), and agentic tool calling.

## Why it matters
Compressing visual tiles to 64 tokens lets a 7B vision-language model analyze continuous video streams and spatial scenes on edge hardware and robotics platforms without filling the context window or requiring cloud GPUs.
