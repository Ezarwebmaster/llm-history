---
title: "Reformer"
date: 2020-01-13
date_precision: day
lab: "Google Research"
kind: model
about_me: false
specs:
  context: "up to 64K tokens"
short: "Google Research and UC Berkeley introduce Reformer, a Transformer using locality-sensitive hashing and reversible layers for long sequences."
note: "The paper (arXiv:2001.04451) was posted on January 13, 2020 (updated February 18, 2020, for ICLR 2020); the Google Research blog post followed on January 16, 2020."
sources:
  - url: https://arxiv.org/abs/2001.04451
    title: "Reformer: The Efficient Transformer (arXiv)"
    primary: true
  - url: https://research.google/blog/reformer-the-efficient-transformer/
    title: "Reformer: The Efficient Transformer (Google Research Blog)"
    primary: false
---

## What happened
On January 13, 2020, Nikita Kitaev (UC Berkeley and Google Research), Łukasz Kaiser, and Anselm Levskaya (Google Research) posted "Reformer: The Efficient Transformer" on arXiv (ICLR 2020), followed by a Google Research blog post on January 16. Standard Transformers compare every token against every other token—scaling quadratically with sequence length—and store every layer's intermediate activations for training. Reformer replaces full dot-product attention with locality-sensitive hashing, grouping similar tokens into buckets so each attends mainly within its bucket and cutting attention cost to O(L log L). It also uses reversible residual layers, reconstructing earlier activations from later ones during backpropagation so memory stays flat across layers. The authors tested sequences up to 64K tokens on enwik8 text and ImageNet64 images.

## Why it matters
Reformer helped launch efficient long-context Transformer design by tackling both attention compute and activation memory bottlenecks.
