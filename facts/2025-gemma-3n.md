---
title: "Gemma 3n"
date: 2025-05-20
date_precision: day
lab: Google DeepMind
kind: model
open_weights: true
about_me: false
short: "Google previews Gemma 3n, a mobile-first multimodal open-weight model using nested MatFormer layers to run in as little as 2 to 3 GB of RAM."
specs:
  parameters: "E2B (5B raw) and E4B (8B raw)"
  context: "32K tokens"
note: "Previewed May 20, 2025 at Google I/O for on-device testing, followed by the full open-weight developer release on June 26, 2025 under Gemma's license terms."
sources:
  - url: https://developers.googleblog.com/en/announcing-gemma-3n-preview-powerful-efficient-mobile-first-ai/
    title: "Announcing Gemma 3n preview: Powerful, efficient, mobile-first AI"
    primary: true
  - url: https://huggingface.co/google/gemma-3n-E4B-it
    title: "google/gemma-3n-E4B-it on Hugging Face"
    primary: false
  - url: https://huggingface.co/google/gemma-3n-E2B-it
    title: "google/gemma-3n-E2B-it on Hugging Face"
    primary: false
---

## What happened
On May 20, 2025, Google previewed Gemma 3n, a mobile-first open-weight model family built to run locally on phones, tablets, and laptops, followed by its full developer release on June 26, 2025. Available in E2B (5B raw parameters) and E4B (8B raw parameters) sizes with a 32K-token context window, it natively accepts text, images, video, and audio (using a MobileNet-V5 vision encoder) across more than 140 languages. Gemma 3n uses MatFormer (a nested "Matryoshka" transformer design containing smaller functional sub-models inside a larger one), Per-Layer Embeddings (caching layer-specific embedding tables locally to lower active memory), and conditional parameter loading (skipping unused vision or audio weights for text-only tasks). Google reports E2B runs in as little as 2 GB of RAM and E4B in 3 GB.

## Why it matters
By shrinking runtime memory far below raw parameter counts, Gemma 3n brought offline audio, image, and text understanding to everyday mobile hardware without cloud inference.
