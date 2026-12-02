---
title: "Beyond Word N-Grams"
date: 1996-07-13
date_precision: day
lab: "AT&T Research"
kind: research
about_me: false
short: "Pereira, Singer and Tishby describe a word-sequence model built on prediction suffix trees, which can look further back than standard word n-grams."
note: "The paper first appeared at the 1995 Workshop on Very Large Corpora at MIT; this date is the arXiv posting of its revised version."
sources:
  - url: https://arxiv.org/abs/cmp-lg/9607016
    title: "Beyond Word N-Grams (arXiv cmp-lg/9607016)"
    primary: true
---

## What happened
In July 1996, Fernando Pereira, Yoram Singer and Naftali Tishby posted "Beyond Word N-Grams" to arXiv. The authors describe a probabilistic model that predicts word sequences using prediction suffix trees, a tree-shaped structure that stores which earlier words help predict the next one. They say efficient data structures let the trees handle unbounded vocabularies, and they evaluate the model experimentally.

## Why it matters
Standard word n-grams look only at a fixed number of words before the next one. This work tried to let a model look further back while staying efficient, one of the threads that led toward later language models.
