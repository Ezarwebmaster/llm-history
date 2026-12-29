---
title: "A Bit of Progress in Language Modeling"
date: 2001-08-09
date_precision: day
lab: Microsoft Research
kind: research
about_me: false
short: "Joshua Goodman combines several language-model improvements over trigrams and measures how they interact."
note: "The arXiv version 1 was submitted on August 9, 2001; the PDF linked here is a later extended version."
sources:
  - url: https://arxiv.org/abs/cs/0108005
    title: "A Bit of Progress in Language Modeling (arXiv cs/0108005)"
    primary: true
---

## What happened
On August 9, 2001, Joshua Goodman of Microsoft Research posted "A Bit of Progress in Language Modeling" on arXiv. The paper studies caching, higher-order n-grams, skipping, interpolated Kneser-Ney smoothing and word clustering, which had been studied one at a time. Goodman tests variations and limits of each technique and combines them. He compares the combination with a Katz-smoothed trigram model that uses no count cutoffs. He reports perplexity reductions between 38% and 50%, depending on training data size.

## Why it matters
The paper shows how much several known techniques gain together, and that some of them interact strongly, especially smoothing and clustering. The paper treats language-model gains as a set of separate techniques that can be measured and combined.
