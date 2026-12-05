---
title: "OpenEuroLLM Prelude 9B"
date: 2026-12-02
date_precision: day
lab: "OpenEuroLLM"
kind: model
open_weights: true
about_me: false
short: "The European OpenEuroLLM consortium releases Prelude 9B, an Apache 2.0 base language model trained on 10 trillion tokens across 35 languages."
specs:
  parameters: "9B"
  context: "256k tokens"
sources:
  - url: https://openeurollm.eu/blog/prelude-announcement
    title: "Prelude 9B: The First Open Model from OpenEuroLLM"
    primary: true
  - url: https://huggingface.co/openeurollm/prelude-base
    title: "openeurollm/prelude-base on Hugging Face"
    primary: true
note: "OpenEuroLLM's announcement blog post dates the release to December 2, 2026, with wider coverage and rollouts following on December 3–4; 2026-12-02 is kept."
---

## What happened
On December 2, 2026, the European Union–backed OpenEuroLLM consortium released Prelude 9B (`openeurollm/prelude-base`), its first open foundation model, under the Apache 2.0 license. Trained on roughly 10 trillion tokens across 1,024 GPUs on Italy's Leonardo supercomputer, the dense 9-billion-parameter text model extends its context window from 4,000 to 256,000 tokens and uses a custom 256,000-entry tokenizer—the dictionary that splits text into word pieces—built for 35 languages, combining English, math, and code with European languages. Alongside the final base weights, OpenEuroLLM published intermediate checkpoints, training code, data configurations, and Weights & Biases training logs, noting that instruction-tuned chat versions will follow.

## Why it matters
Unlike releases that publish only final weights, Prelude 9B shares the full pretraining recipe and checkpoints on European public supercomputing infrastructure, giving researchers a transparent multilingual base to audit and fine-tune.
