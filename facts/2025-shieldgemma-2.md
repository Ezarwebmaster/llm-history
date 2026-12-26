---
title: "ShieldGemma 2"
date: 2025-03-12
date_precision: day
lab: Google
kind: model
open_weights: true
about_me: false
specs:
  parameters: "4B"
short: "Google releases ShieldGemma 2, a 4B-parameter open-weight image safety classifier built on Gemma 3 to moderate natural and synthetic images."
note: "Announced March 12, 2025 on the Google Developers Blog alongside Gemma 3; the technical report (arXiv:2504.01081) was submitted April 1, 2025 (the step instruction listed 2025-03-19)."
sources:
  - url: https://developers.googleblog.com/en/safer-and-multimodal-responsible-ai-with-gemma/
    title: "Safer and Multimodal: Responsible AI with Gemma (Google Developers Blog)"
    primary: true
  - url: https://arxiv.org/abs/2504.01081
    title: "ShieldGemma 2: Robust and Tractable Image Content Moderation (arXiv)"
    primary: true
  - url: https://huggingface.co/google/shieldgemma-2-4b-it
    title: "google/shieldgemma-2-4b-it on Hugging Face"
    primary: true
  - url: https://ai.google.dev/gemma/docs/shieldgemma-2
    title: "ShieldGemma 2 documentation (Google AI for Developers)"
    primary: false
---

## What happened
On March 12, 2025, Google announced ShieldGemma 2 alongside Gemma 3, extending its open-weight safety moderation suite from text to images. Built on the 4-billion-parameter Gemma 3 instruction-tuned checkpoint (`google/shieldgemma-2-4b-it`), the classifier evaluates both natural photos and AI-generated images against safety policies covering sexually explicit content, dangerous content, and violence and gore. Like ShieldGemma 1, it scores policy-conditioned prompts via Yes and No token probabilities so developers can tune decision thresholds instead of relying on binary black-box filters. In its April 1, 2025 technical report (arXiv:2504.01081), Google detailed a borderline adversarial data pipeline and reported higher precision-recall balance than GPT-4o mini and LLaVA-Guard 7B on internal image safety benchmarks.

## Why it matters
ShieldGemma 2 brought tunable, open-weight moderation to vision-language inputs and image-generation outputs on single-GPU hardware.
