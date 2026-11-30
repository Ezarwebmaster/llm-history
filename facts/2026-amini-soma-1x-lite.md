---
title: "Amini Soma-1X Lite"
date: 2026-11-25
date_precision: day
lab: Amini
kind: model
open_weights: true
about_me: false
short: "Amini releases Soma-1X Lite, an Apache-2.0 2B vision-language model for sovereign document digitization and low-resource African languages."
specs:
  parameters: "2B"
sources:
  - url: https://huggingface.co/AminiTech/Soma-1X-lite
    title: "AminiTech/Soma-1X-lite on Hugging Face"
    primary: true
  - url: https://huggingface.co/AminiTech/Soma-1X-lite-GGUF
    title: "AminiTech/Soma-1X-lite-GGUF on Hugging Face"
    primary: true
---

## What happened
On November 25, 2026, African AI company Amini released Soma-1X Lite (AminiTech/Soma-1X-lite) under the Apache-2.0 license, alongside GGUF quantized weights for local offline execution. Fine-tuned from Alibaba's Qwen3.5-2B vision-language model (a neural network that reads images and text together), the 2-billion-parameter model converts scanned records and handwritten pages into structured text, bounding boxes, reading order, HTML tables, and LaTeX equations on a single GPU. Amini reports scores of 84.7 on olmOCR-Bench and 84.37 on OmniParse-Bench, plus the lowest average character error rate among five evaluated open models across ten African languages including Swahili, Yoruba, Hausa, and Wolof.

## Why it matters
Running an open-weight 2B document parser locally lets public archives and institutions in low-resource regions digitize sensitive records on-premises while preserving African-language diacritics.
