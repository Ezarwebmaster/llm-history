---
title: "Mistral Multimodal Embed"
date: 2026-11-30
date_precision: day
lab: "Mistral AI"
kind: model
open_weights: true
about_me: false
short: "Mistral AI releases Mistral Multimodal Embed (Clipstral), a 1.24B open-weight model mapping text, images and video into one shared space."
specs:
  parameters: "1.24B"
sources:
  - url: https://mistral.ai/news/mistral-multimodal-embed/
    title: "Mistral Multimodal Embed"
    primary: true
  - url: https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B
    title: "mistralai/Mistral-Multimodal-Embed-1B (Hugging Face)"
---

## What happened
On November 30, 2026, Mistral AI released Mistral Multimodal Embed, codenamed Clipstral, with open weights under the Apache 2.0 license on Hugging Face. The 1.24-billion-parameter dual-encoder model pairs a 409-million-parameter vision encoder for native-resolution images, a 50-million-parameter video encoder for 16-frame clips, and a 783-million-parameter multilingual text encoder. It converts text, images and video into 1,024-number vectors called embeddings—numeric coordinates that place related items close together—for cross-modal search, zero-shot classification and dataset deduplication. Mistral says it leads open-weight multimodal models up to 4 billion parameters on image and video retrieval and classification benchmarks.

## Why it matters
Search systems often rely on separate models for text, images and video. A compact Apache 2.0 encoder that aligns all three lets developers build multimodal retrieval pipelines on modest hardware.
