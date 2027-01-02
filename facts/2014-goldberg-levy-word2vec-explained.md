---
title: "word2vec Explained derives negative-sampling word embeddings"
date: 2014-02-15
date_precision: day
lab: Bar-Ilan University
kind: research
about_me: false
short: "Yoav Goldberg and Omer Levy publish a step-by-step mathematical derivation of Mikolov et al.'s skip-gram negative-sampling objective in word2vec."
sources:
  - url: https://arxiv.org/abs/1402.3722
    title: "word2vec Explained: deriving Mikolov et al.'s negative-sampling word-embedding method"
    primary: true
---

## What happened
On February 15, 2014, Bar-Ilan University researchers Yoav Goldberg and Omer Levy posted a technical note on arXiv unpacking the equations behind Google's `word2vec` software. Focusing on skip-gram with negative sampling—a training method that learns numeric word vectors by teaching a model to distinguish real neighboring words in text from randomly drawn noise words—they derived the objective function step by step from Tomas Mikolov and colleagues' 2013 paper, linking the probability of observed word-context pairs to the actual parameter updates.

## Why it matters
Although `word2vec` embeddings were already spreading across natural language processing, the original papers gave only brief intuition for the negative-sampling formula. Making the optimization objective explicit helped researchers analyze and adapt word-embedding training, paving the way for theoretical links to word-co-occurrence matrix factorization.
