---
title: "GigaChat 4"
date: 2026-11-26
date_precision: day
lab: Sber
kind: model
open_weights: true
about_me: false
short: "Sber releases GigaChat 4, open-weight hybrid MoE models including a 708B flagship with a 1-million-token context window under the MIT license."
specs:
  parameters: "708B total, 41B active"
  context: "1M tokens"
sources:
  - url: https://huggingface.co/ai-sage/GigaChat4-708B-A41B
    title: "ai-sage/GigaChat4-708B-A41B on Hugging Face"
    primary: true
  - url: https://huggingface.co/ai-sage/GigaChat4-37B-A4B
    title: "ai-sage/GigaChat4-37B-A4B on Hugging Face"
    primary: true
---

## What happened
On November 26, 2026, at the AI Journey conference in Moscow, Sber introduced GigaChat 4 and published model weights under the permissive MIT license on Hugging Face. The family is led by GigaChat4-708B-A41B, a mixture-of-experts model (activating 41 billion of 708 billion parameters per token), alongside a compact 37B variant. Featuring a hybrid architecture combining sparse attention with linear attention layers, it achieves an effective 1-million-token context window with a reduced memory footprint, supporting both instant response and autonomous multi-step agentic planning.

## Why it matters
Releasing a 708-billion-parameter long-context mixture-of-experts model under the MIT license made frontier-scale autonomous agent capabilities accessible for open commercial deployment.
