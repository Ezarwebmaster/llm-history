---
title: "MedGemma 1.0"
date: 2025-05-20
date_precision: day
lab: Google
kind: model
open_weights: true
about_me: false
short: "Google releases MedGemma 1.0, its first family of open-weight medical text and vision models built on Gemma 3 under Health AI Developer Foundations."
specs:
  parameters: "4B multimodal, 27B text-only"
  context: "128K tokens"
note: "Launched May 20, 2025 at Google I/O with 4B multimodal and 27B text-only models; Google added the 27B multimodal model and technical report on July 9, 2025."
sources:
  - url: https://developers.google.com/health-ai-developer-foundations/medgemma
    title: "MedGemma | Health AI Developer Foundations"
    primary: true
  - url: https://huggingface.co/google/medgemma-4b-it
    title: "google/medgemma-4b-it on Hugging Face"
    primary: true
  - url: https://huggingface.co/google/medgemma-27b-text-it
    title: "google/medgemma-27b-text-it on Hugging Face"
    primary: false
  - url: https://arxiv.org/abs/2507.05201
    title: "MedGemma Technical Report"
    primary: false
---

## What happened
On May 20, 2025, at Google I/O, Google released MedGemma 1.0 under Health AI Developer Foundations (HAI-DEF) as open-weight medical models built on Gemma 3 with a 128K-token context window. The launch included 4B pretrained and instruction-tuned multimodal variants (`medgemma-4b-pt`, `medgemma-4b-it`) and a 27B text-only model (`medgemma-27b-text-it`). The 4B models pair Gemma 3 with MedSigLIP, a vision encoder derived from SigLIP and trained on de-identified radiology, dermatology, ophthalmology, and pathology images. On July 9, 2025, Google added a 27B multimodal model and technical report showing 64.4% (4B) and 87.7% (27B text, zero-shot) on MedQA, versus 50.7% and 74.9% for base Gemma 3.

## Why it matters
Open medical weights let hospitals and researchers adapt clinical text and imaging assistants locally rather than sending patient records to external cloud APIs.
