---
title: "EXAONE 4.0"
date: 2025-07-15
date_precision: day
lab: "LG AI Research"
kind: model
open_weights: true
about_me: false
replaces: 2025-exaone-4-0
short: "LG AI Research releases EXAONE 4.0, open-weight 32B and 1.2B models unifying fast response and chain-of-thought reasoning in a single architecture."
specs:
  parameters: "32B and 1.2B"
  context: "128K (32B), 64K (1.2B)"
sources:
  - url: https://arxiv.org/abs/2507.11407
    title: "EXAONE 4.0: Unified Large Language Models Integrating Non-reasoning and Reasoning Modes"
    primary: true
  - url: https://huggingface.co/LGAI-EXAONE/EXAONE-4.0-32B
    title: "LGAI-EXAONE/EXAONE-4.0-32B on Hugging Face"
    primary: true
  - url: https://huggingface.co/LGAI-EXAONE/EXAONE-4.0-1.2B
    title: "LGAI-EXAONE/EXAONE-4.0-1.2B on Hugging Face"
    primary: true
---

## What happened
On July 15, 2025, LG AI Research released EXAONE 4.0, an open-weight language model family combining a direct non-reasoning mode for rapid answers and a step-by-step reasoning mode for complex math, coding, and logic within one checkpoint. Published in 32-billion-parameter (128K-token context, specifically 131,072 tokens) and 1.2-billion-parameter (64K-token context, specifically 65,536 tokens) sizes, the models support native tool calling for agent workflows and trilingual proficiency across English, Korean, and Spanish. On the 32B variant, LG paired local sliding-window attention (which restricts most layers to nearby tokens) with global full-attention layers in a 3:1 ratio to reduce memory use over long inputs.

## Why it matters
Merging quick chat responses and multi-step reasoning into a single open-weight model family removed the need to deploy separate specialist checkpoints for everyday queries and harder problem-solving.
