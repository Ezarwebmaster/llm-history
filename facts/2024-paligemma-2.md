---
title: "PaliGemma 2"
date: 2024-12-05
date_precision: day
lab: Google
kind: model
open_weights: true
about_me: false
short: "Google releases PaliGemma 2, upgrading its open-weights vision-language family to Gemma 2 decoders across 3B, 10B, and 28B parameter scales."
specs:
  parameters: "3B, 10B, 28B"
note: "Google announced PaliGemma 2 on December 5, 2024 on the Google Developers Blog; the companion technical report (arXiv:2412.03555) was submitted on December 4, 2024."
sources:
  - url: https://developers.googleblog.com/en/introducing-paligemma-2-powerful-vision-language-models-simple-fine-tuning/
    title: "Introducing PaliGemma 2: Powerful Vision-Language Models, Simple Fine-Tuning"
    primary: true
  - url: https://ai.google.dev/gemma/docs/paligemma/paligemma-2-model-card
    title: "PaliGemma 2 Model Card | Google AI for Developers"
    primary: true
  - url: https://arxiv.org/abs/2412.03555
    title: "PaliGemma 2: A Family of Versatile VLMs for Transfer"
    primary: false
  - url: https://huggingface.co/blog/paligemma2
    title: "Welcome PaliGemma 2 – New vision language models by Google"
    primary: false
---

## What happened
On December 5, 2024, Google released PaliGemma 2, an open-weights family of vision-language models upgrading the May 2024 PaliGemma architecture from Gemma 1 to Gemma 2 text decoders. Each variant pairs a 400-million-parameter SigLIP-So400m vision encoder (which converts images into visual embeddings) with Gemma 2 2B, 9B, or 27B language models, yielding 3B, 10B, and 28B parameter checkpoints trained at 224x224, 448x448, and 896x896 pixel resolutions. Distributed on Hugging Face, Kaggle, and Vertex AI Model Garden, the base pretrained (`pt`) models were built for downstream fine-tuning and evaluated across more than 30 transfer tasks—adding table structure, molecular formula, optical music score, long-captioning, and chest radiography report benchmarks—before Google followed up with ready-to-prompt PaliGemma 2 Mix checkpoints on February 19, 2025.

## Why it matters
Scaling open vision-language base models across three parameter tiers and three image resolutions let developers match visual detail and compute budget when fine-tuning for specialized document or scientific tasks.
