---
title: "Reformer"
date: 2020-01-13
date_precision: day
lab: "Google Research"
kind: model
about_me: false
replaces: 2020-reformer
short: "Researchers at Google and UC Berkeley introduce Reformer, a Transformer redesigned to use less memory and computation on long sequences."
sources:
  - url: https://arxiv.org/abs/2001.04451
    title: "Reformer: The Efficient Transformer (arXiv)"
    primary: true
  - url: https://arxiv.org/pdf/2001.04451
    title: "Reformer: The Efficient Transformer (full paper)"
  - url: https://research.google/blog/reformer-the-efficient-transformer/
    title: "Reformer: The Efficient Transformer (Google Research Blog)"
note: "The paper was posted on January 13, 2020 and revised on February 18 for the ICLR 2020 conference; Google's blog post is dated January 16, 2020."
---

## What happened
On January 13, 2020, Nikita Kitaev, Łukasz Kaiser and Anselm Levskaya posted the Reformer paper. A standard Transformer compares every token, or piece of text, with every other, so its cost climbs steeply as the input grows. Reformer sorts similar tokens into groups and compares mainly within them. It also recomputes intermediate results during training instead of storing them for every layer.

The authors tested it on sequences of 64,000 tokens for text (enwik8) and 12,000 for images (ImageNet64).

## Why it matters
Memory and computation limited how much a Transformer could read at once. The authors reported results on par with standard Transformers, with much less memory and more speed on long sequences. Google's blog post said the design could handle up to 1 million words on a single accelerator chip with 16 GB of memory.
