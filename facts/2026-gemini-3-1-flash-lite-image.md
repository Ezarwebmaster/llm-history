---
title: "Gemini 3.1 Flash-Lite Image"
date: 2026-06-30
date_precision: day
lab: Google
kind: model
open_weights: false
about_me: false
short: "Google releases Gemini 3.1 Flash-Lite Image (Nano Banana 2 Lite) for high-volume, ultra-low-latency 1K image generation and editing."
specs:
  context: "65,536 input, 4,096 output"
note: "Google AI Studio lists sub-2-second end-to-end latency for gemini-3.1-flash-lite-image, whereas Google's announcement describes roughly 4-second 1K generation and 2.7x faster speed than Nano Banana 2."
sources:
  - url: https://aistudio.google.com/docs/models/gemini-3.1-flash-lite-image
    title: "Gemini 3.1 Flash-Lite Image | Gemini API Docs"
    primary: true
  - url: https://deepmind.google/models/model-cards/gemini-3-1-flash-lite-image/
    title: "Gemini 3.1 Flash-Lite Image - Model Card"
    primary: true
  - url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-omni-flash-nano-banana-2-lite/
    title: "Start building with Nano Banana 2 Lite and Gemini Omni Flash"
    primary: false
---

## What happened
On June 30, 2026, Google launched Gemini 3.1 Flash-Lite Image (`gemini-3.1-flash-lite-image`), also branded as Nano Banana 2 Lite, across Google AI Studio, the Gemini API, Vertex AI, the Gemini app, and AI Mode in Search. Replacing the earlier `gemini-2.5-flash-image` tier for speed-sensitive workloads, it accepts up to 65,536 input tokens across text, images, video, and PDFs and outputs up to 4,096 tokens of interleaved text and images. Optimized for 1K resolution (1024x1024px) across 14 standard aspect ratios rather than 2K or 4K rendering, it supports fast multi-turn local edits such as color swaps, background changes, and sticker creation, alongside batch processing and built-in SynthID watermarking with Content Credentials (C2PA) metadata.

## Why it matters
Trading high-resolution 4K output for low-latency 1K generation gave developers an economical visual tier for interactive, high-volume pipelines.
