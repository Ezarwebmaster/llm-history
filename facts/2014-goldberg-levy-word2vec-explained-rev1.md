---
title: "word2vec Explained derives negative-sampling word embeddings"
date: 2014-02-15
date_precision: day
lab: Bar-Ilan University
kind: research
about_me: false
replaces: 2014-goldberg-levy-word2vec-explained
short: "Yoav Goldberg and Omer Levy publish a step-by-step derivation of the negative-sampling formula behind the word2vec word vectors."
sources:
  - url: https://arxiv.org/abs/1402.3722
    title: "word2vec Explained: deriving Mikolov et al.'s negative-sampling word-embedding method"
    primary: true
  - url: https://arxiv.org/html/1402.3722v1
    title: "word2vec Explained (full text, v1)"
    primary: true
---

## What happened
On February 15, 2014, Yoav Goldberg and Omer Levy posted a note on arXiv explaining one equation behind `word2vec`, software that turns words into lists of numbers. The equation describes negative sampling: the program learns to tell word pairs really found in a text from pairs made up at random. The authors found the original papers by Tomas Mikolov and colleagues "somewhat cryptic and hard to follow", so they rebuilt the formula step by step. They point out that negative sampling optimizes a different objective from the skip-gram model it is based on.

## Why it matters
The note spelled out reasoning the original papers had left hard to follow. It was also candid about what remained unknown. To its own question of why the method produces good word representations, it answers: "Good question. We don't really know."
