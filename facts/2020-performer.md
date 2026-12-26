---
title: "Performer"
date: 2020-09-30
date_precision: day
lab: "Google Research"
kind: model
about_me: false
short: "Google Research and collaborators introduce Performer, a Transformer approximating softmax attention in linear time and space via FAVOR+."
note: "The paper (arXiv:2009.14794) was submitted on September 30, 2020 (later presented at ICLR 2021); the Google Research blog post appeared on October 23, 2020."
sources:
  - url: https://arxiv.org/abs/2009.14794
    title: "Rethinking Attention with Performers (arXiv)"
    primary: true
  - url: https://research.google/blog/rethinking-attention-with-performers/
    title: "Rethinking Attention with Performers (Google Research Blog)"
    primary: false
---

## What happened
On September 30, 2020, Krzysztof Choromanski, Valerii Likhosherstov, David Dohan, and colleagues from Google Research, DeepMind, Cambridge, and the Alan Turing Institute posted "Rethinking Attention with Performers" on arXiv (ICLR 2021 oral), followed by a Google Research blog post on October 23. Standard Transformers compute softmax attention over every token pair, so memory and time grow with the square of sequence length. Performer introduces FAVOR+ (Fast Attention Via positive Orthogonal Random features), approximating the exponential attention kernel—the math scoring token similarity—using positive, mutually perpendicular random feature maps. This avoids forming the full pairwise matrix, giving linear time and space scaling without sparsity or low-rank assumptions. The authors tested Performers on PG-19 text, ImageNet64 pixels, and protein sequences.

## Why it matters
Performer showed full-rank softmax attention can be approximated mathematically with linear scaling, extending Transformers to longer text and biological sequences.
