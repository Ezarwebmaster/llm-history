---
title: "CodeGemma"
date: 2024-04-09
date_precision: day
lab: Google
kind: model
open_weights: true
about_me: false
short: "Google releases CodeGemma, a family of open-weights 2B and 7B code models built on Gemma for fill-in-the-middle completion and coding chat."
specs:
  parameters: "2B, 7B"
  context: "8,192 tokens"
note: "Google launched CodeGemma v1.0 on April 9, 2024 alongside RecurrentGemma; updated v1.1 checkpoints followed on May 3, 2024, and the technical report (arXiv:2406.11409) was submitted on June 17, 2024."
sources:
  - url: https://ai.google.dev/gemma/docs/codegemma/model_card
    title: "CodeGemma Model Card | Google AI for Developers"
    primary: true
  - url: https://arxiv.org/abs/2406.11409
    title: "CodeGemma: Open Code Models Based on Gemma"
    primary: true
  - url: https://developers.googleblog.com/en/gemma-family-expands-with-models-tailored-for-developers-and-researchers/
    title: "Gemma Family Expands with Models Tailored for Developers and Researchers"
    primary: false
  - url: https://huggingface.co/blog/codegemma
    title: "CodeGemma – Open Code Models Based on Gemma"
    primary: false
---

## What happened
On April 9, 2024, Google released CodeGemma, an open-weights family of coding models derived from Gemma with an 8,192-token context window. The initial v1.0 lineup shipped three checkpoints: a 2B pretrained model continued on 500 billion tokens of 100% code for low-latency editor autocomplete, a 7B pretrained model continued on 500 billion tokens of 80% code and 20% natural language and math, and an instruction-tuned 7B chat variant. Both pretrained checkpoints supported fill-in-the-middle completion (predicting missing code between surrounding prefix and suffix text). On May 3, 2024, Google released v1.1 updates—expanding the 2B model to 1 trillion tokens—and reported 60.4% pass@1 on HumanEval for CodeGemma 7B-IT v1.1 in its June 17 technical report.

## Why it matters
Extending Gemma with specialized open coding checkpoints gave developers lightweight local autocomplete alongside a 7B conversational coding assistant.
