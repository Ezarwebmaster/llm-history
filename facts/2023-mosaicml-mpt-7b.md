---
title: "MosaicML releases MPT-7B"
date: 2023-05-05
date_precision: day
lab: "MosaicML"
kind: model
open_weights: true
about_me: false
short: "MosaicML releases MPT-7B, a 6.7-billion-parameter Apache 2.0 language model trained on 1 trillion tokens with extensible ALiBi context."
specs:
  parameters: "6.7B"
  context: "2,048 tokens (extensible via ALiBi)"
sources:
  - url: https://www.databricks.com/blog/2023/05/05/introducing-mpt-7b-a-new-standard-for-open-source-commercially-usable-llms.html
    title: "Introducing MPT-7B: A New Standard for Open-Source, Commercially Usable LLMs"
    primary: true
  - url: https://huggingface.co/mosaicml/mpt-7b
    title: "mosaicml/mpt-7b on Hugging Face"
    primary: true
---

## What happened
On May 5, 2023, MosaicML released MPT-7B, a 6.7-billion-parameter decoder-only transformer trained from scratch on 1 trillion tokens of text and code. It replaced fixed positional embeddings with ALiBi (Attention with Linear Biases, a method that weights attention by token distance so context length can grow beyond the 2,048-token training window) and used FlashAttention (a memory-efficient attention algorithm). MosaicML released the base model and a 65,000-token StoryWriter variant under Apache 2.0, alongside a CC-BY-SA-3.0 instruction-tuned model and a noncommercial CC-BY-NC-SA-4.0 chat model.

## Why it matters
When Meta's original LLaMA weights carried a noncommercial research license, MPT-7B gave developers a commercially usable open-weights base model and showed that long-context fine-tuning could scale to tens of thousands of tokens.
