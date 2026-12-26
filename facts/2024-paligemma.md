---
title: "PaliGemma"
date: 2024-05-14
date_precision: day
lab: Google
kind: model
open_weights: true
about_me: false
short: "Google releases PaliGemma, its first open-weights vision-language model in the Gemma family, pairing a SigLIP image encoder with Gemma 2B."
specs:
  parameters: "3B"
note: "Announced on May 14, 2024 at Google I/O; the companion technical report (arXiv:2407.07726) followed on July 10, 2024."
sources:
  - url: https://developers.googleblog.com/en/gemma-family-and-toolkit-expansion-io-2024/
    title: "Introducing PaliGemma, Gemma 2, and an Upgraded Responsible AI Toolkit"
    primary: true
  - url: https://gemma.ai/models/paligemma/
    title: "PaliGemma - Gemma Docs"
    primary: true
  - url: https://huggingface.co/blog/paligemma
    title: "PaliGemma – Google's Cutting-Edge Open Vision Language Model"
    primary: false
  - url: https://arxiv.org/abs/2407.07726
    title: "PaliGemma: A versatile 3B VLM for transfer"
    primary: false
---

## What happened
On May 14, 2024, at Google I/O, Google released PaliGemma, the first open-weights vision-language model in the Gemma family, inspired by its PaLI-3 research. The roughly 3-billion-parameter model connects a SigLIP-So400m vision encoder (which turns images into token embeddings) via a linear projection layer to a Gemma-2B text decoder, taking images and text prompts to generate text. Google published pretrained (`pt`), multi-task (`mix`), and benchmark-specific (`ft`) checkpoints at 224x224, 448x448, and 896x896 pixel resolutions across Hugging Face, Kaggle, GitHub, and Vertex AI Model Garden. Designed for fine-tuning rather than open-ended chat, it handles image and short-video captioning, visual question answering, text reading in images, object detection, and segmentation, and was evaluated across nearly 40 tasks in a July 10, 2024 report.

## Why it matters
PaliGemma brought Google's lightweight open-weights approach to multimodal tasks, giving researchers a compact base model easy to adapt on a single accelerator.
