---
title: "Hugging Face Transformers 5.0"
date: 2026-01-26
date_precision: day
lab: "Hugging Face"
kind: product
about_me: false
short: "Hugging Face ships Transformers 5.0 with new ways to load model weights and build the tools that split text into tokens."
sources:
  - url: https://github.com/huggingface/transformers/releases/tag/v5.0.0
    title: "Transformers v5 release notes"
    primary: true
  - url: https://pypi.org/project/transformers/5.0.0/
    title: "Transformers 5.0.0 release on PyPI"
  - url: https://huggingface.co/blog/transformers-v5
    title: "Hugging Face's Transformers v5 preview"
note: "The December 1, 2025 blog post accompanied the first release candidate. The January 26, 2026 date is for the stable 5.0.0 release."
---

## What happened
Hugging Face released the stable version of Transformers 5.0. The Python library can now reshape, join or split a model's learned weights as it loads them. It also simplifies building a tokenizer, the tool that breaks text into the pieces a language model reads. Hugging Face announced a plan to issue minor releases weekly so support for new models could reach users sooner.

## Why it matters
Transformers gives tools for training and running models a shared description of how each model is built. Adapting weights as they load helps developers use that shared description even when different tools expect the weights to be arranged differently.
