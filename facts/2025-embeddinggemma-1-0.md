---
title: "EmbeddingGemma 1.0"
date: 2025-09-04
date_precision: day
lab: Google DeepMind
kind: model
open_weights: true
about_me: false
short: "Google DeepMind releases EmbeddingGemma, a 308M-parameter open-weight text embedding model built on Gemma 3 for offline, on-device search and retrieval."
specs:
  parameters: "308M"
  context: "2,048 tokens"
sources:
  - url: https://developers.googleblog.com/en/introducing-embeddinggemma-the-best-in-class-open-model-for-on-device-embeddings/
    title: "Introducing EmbeddingGemma: The Best-in-Class Open Model for On-Device Embeddings"
    primary: true
  - url: https://huggingface.co/google/embeddinggemma-300m
    title: "google/embeddinggemma-300m on Hugging Face"
    primary: true
  - url: https://arxiv.org/abs/2509.20354
    title: "EmbeddingGemma: Powerful and Lightweight Text Representations"
    primary: true
---

## What happened
On September 4, 2025, Google DeepMind released EmbeddingGemma (`google/embeddinggemma-300m`), followed by its technical report on September 24, 2025. Built from Gemma 3 using an encoder-decoder adaptation and distillation from Gemini Embedding, the 308M-parameter open-weight model maps text up to 2,048 tokens across more than 100 languages into 768-dimensional embeddings (numeric vectors used to match related items). Using Matryoshka Representation Learning (letting vectors be shortened to 512, 256, or 128 dimensions with modest accuracy loss) and quantization-aware training (preserving accuracy when weights are compressed), it fits under 200 MB of memory and runs in under 15 milliseconds on EdgeTPU for 256-token inputs. Google reports MTEB scores of 61.15 Multilingual (v2), 69.67 English (v2), and 68.76 Code (v1), leading models under 500M parameters.

## Why it matters
High multilingual retrieval quality inside a sub-200 MB footprint brought offline semantic search and local retrieval-augmented generation (grounding answers in local files) to phones and laptops.
