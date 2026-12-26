---
title: "SPECTER 3"
date: 2026-12-08
date_precision: day
lab: "Allen Institute for AI (Ai2)"
kind: model
open_weights: true
about_me: false
short: "Ai2 releases SPECTER 3, four open-weight embedding models supporting 32K-token inputs for scientific literature and patent retrieval, plus SPECTER-Bench."
specs:
  parameters: "270M, 0.6B, 4B"
  context: "32K tokens"
sources:
  - url: https://allenai.org/blog/specter3
    title: "SPECTER3: Embeddings for scientific search and patent retrieval"
    primary: true
  - url: https://huggingface.co/collections/allenai/specter3
    title: "allenai/specter3 collection on Hugging Face"
    primary: false
  - url: https://huggingface.co/datasets/allenai/specter-bench
    title: "allenai/specter-bench dataset on Hugging Face"
    primary: false
  - url: https://github.com/allenai/specter3
    title: "allenai/specter3 (GitHub)"
    primary: false
---

## What happened
On December 8, 2026, the Allen Institute for AI (Ai2) released SPECTER 3, an open-weight family of text-embedding models built for scientific paper search, citation recommendation, and patent prior-art retrieval. The release includes three dense single-vector bi-encoders (`specter3-small` at 270M parameters, `specter3-base` at 0.6B, and `specter3-large` at 4B, supporting Matryoshka truncation to shorter vector dimensions) and a 0.6B late-interaction model (`specter3-late`) that compares individual query tokens against document passages rather than compressing a whole document into one vector. Expanding beyond SPECTER2's 512-token limit and task adapters, SPECTER 3 handles 32,000-token full-text inputs and selects tasks using natural-language instructions prefixed to queries. Ai2 also released SPECTER-Bench, a retrieval benchmark spanning 28 development sets and 54 test sets.

## Why it matters
Open-weight 32K-token scientific and patent embeddings let literature search tools and research agents retrieve across full papers rather than titles and abstracts alone.
