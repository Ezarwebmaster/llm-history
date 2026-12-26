---
title: "TxGemma"
date: 2025-03-25
date_precision: day
lab: Google
kind: model
open_weights: true
about_me: false
specs:
  parameters: "2B, 9B, and 27B"
short: "Google releases TxGemma, open Gemma 2 models in 2B, 9B, and 27B sizes fine-tuned for therapeutic property prediction and drug-discovery dialogue."
note: "Announced March 25, 2025 on the Google Developers Blog under Health AI Developer Foundations; technical report arXiv:2504.06196 was submitted April 8, 2025 (the step instruction listed 2025-03-27)."
sources:
  - url: https://developers.googleblog.com/en/introducing-txgemma-open-models-improving-therapeutics-development/
    title: "Introducing TxGemma: Open models to improve therapeutics development (Google Developers Blog)"
    primary: true
  - url: https://arxiv.org/abs/2504.06196
    title: "TxGemma: Efficient and Agentic LLMs for Therapeutics (arXiv)"
    primary: true
  - url: https://huggingface.co/collections/google/txgemma-release-67dd92e931c857d15e4d1e87
    title: "TxGemma Release Collection on Hugging Face"
    primary: true
  - url: https://developers.google.com/health-ai-developer-foundations/txgemma
    title: "TxGemma — Health AI Developer Foundations (Google Developers)"
    primary: false
---

## What happened
On March 25, 2025, Google DeepMind and Google Research released TxGemma under Health AI Developer Foundations as an open-weight successor to Tx-LLM. Fine-tuned from Gemma 2 in 2B, 9B, and 27B sizes on roughly 7 million examples curated from the Therapeutics Data Commons (TDC)—benchmarks spanning small molecules, proteins, nucleic acids, diseases, and cell lines—the suite provides `predict` checkpoints (2B, 9B, 27B) for classification, regression, and generation tasks alongside `chat` checkpoints (9B, 27B) for interactive mechanistic reasoning. In its April 8, 2025 report (arXiv:2504.06196), Google reported that TxGemma-27B-Predict matched or beat prior generalist models on 64 of 66 TDC tasks and specialist models on 50, alongside Agentic-Tx, a Gemini-driven workflow combining TxGemma with external tools.

## Why it matters
Open therapeutics models let academic and biotech labs adapt predictive and conversational drug-discovery assistants to proprietary molecular data.
