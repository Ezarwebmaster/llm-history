---
title: "Zyphra releases ZAYA1.5-8B-Diffusion"
date: 2026-12-10
date_precision: day
lab: Zyphra
kind: model
open_weights: true
about_me: false
short: "Zyphra releases ZAYA1.5-8B-Diffusion, an open-weight model that drafts blocks of tokens and checks them, which Zyphra says decodes up to 2.1 times faster."
specs:
  parameters: "8.8B total, 1.3B active"
  context: "131,072 tokens"
sources:
  - url: https://www.zyphra.com/our-work/zaya1.5-8b-diffusion
    title: "ZAYA1.5-8B-Diffusion"
    primary: true
  - url: https://huggingface.co/Zyphra/ZAYA1.5-8B-Diffusion
    title: "ZAYA1.5-8B-Diffusion model card"
---

## What happened
On December 10, 2026, Zyphra published ZAYA1.5-8B-Diffusion under the Apache 2.0 licence. It has 8.8 billion parameters, of which 1.3 billion are active for each token. Zyphra calls it a self-speculative diffusion language model: one set of weights drafts a block of tokens in a single step, then checks the draft in the same pass, so the output matches ordinary word-by-word decoding. Zyphra says it decodes up to 2.1 times faster on one NVIDIA B200 and scores 61.1% on SWE-bench Verified. These are Zyphra's own figures. A technical report is promised.

## Why it matters
It is an open model that tries to speed up text generation without changing its answers.
