---
title: "OpenEmbed-9B"
date: 2026-12-02
date_precision: day
lab: "UC Santa Cruz, UNC & UC Berkeley"
kind: model
open_weights: true
about_me: false
specs:
  parameters: "9B"
short: "UC Santa Cruz, UNC Chapel Hill, and UC Berkeley release OpenEmbed-9B, an open-recipe multimodal embedding model with training data and code."
sources:
  - url: https://huggingface.co/UCSC-VLAA/OpenEmbed-9B
    title: "UCSC-VLAA/OpenEmbed-9B on Hugging Face"
    primary: true
  - url: https://arxiv.org/abs/2612.02432
    title: "OpenEmbed: A Family of Frontier Multimodal Embedding Models with Open Data, Code, and Weights (arXiv:2612.02432)"
    primary: true
  - url: https://github.com/UCSC-VLAA/OpenEmbed
    title: "UCSC-VLAA/OpenEmbed on GitHub"
    primary: false
note: "OpenEmbed-9B and its GitHub repository were published on December 2, 2026 alongside the public release of arXiv:2612.02432 (submitted December 1, 2026); the December 2, 2026 launch date is kept."
---

## What happened
On December 2, 2026, researchers at UC Santa Cruz, UNC Chapel Hill, and UC Berkeley released OpenEmbed-9B (`UCSC-VLAA/OpenEmbed-9B`), the flagship of an open multimodal embedding series alongside 0.8B, 2B, and 4B checkpoints. Fine-tuned from `Qwen3.5-9B-Base`, it maps text, images, and visual document pages into shared 4,096-dimensional embeddings—numeric vectors used to match related items—under CC BY-NC 4.0 weights and Apache 2.0 code. Training spanned 122 public datasets totaling 51 million query-target pairs, pairing contrastive learning, which pulls matching pairs together in vector space, with decoupled distillation from cached teacher vectors.

## Why it matters
Unlike embedding releases sharing only weights or APIs, OpenEmbed publishes its full post-training dataset mixture, teacher vectors, and code, while its authors report MMEB-V2 scores of 81.1 on image tasks and 82.4 on visual documents.
