---
title: "Hierarchical Probabilistic Neural Network Language Model"
date: 2005-01-01
date_precision: month
lab: "University of Montreal"
kind: research
about_me: false
short: "Frédéric Morin and Yoshua Bengio introduce a binary-tree output layer for neural language models at AISTATS 2005, speeding up training roughly 200-fold."
sources:
  - url: https://proceedings.mlr.press/r5/morin05a.html
    title: "Hierarchical Probabilistic Neural Network Language Model (AISTATS 2005)"
    primary: true
  - url: https://proceedings.mlr.press/r5/
    title: "Proceedings of the Tenth International Workshop on Artificial Intelligence and Statistics (PMLR Vol. R5)"
    primary: false
note: "PMLR Volume R5 records the Tenth International Workshop on Artificial Intelligence and Statistics (AISTATS 2005) as January 6–8, 2005 in Barbados (pp. 246–252), so the event is dated by month."
---

## What happened
In January 2005, at AISTATS 2005 in Barbados, Frédéric Morin and Yoshua Bengio of the University of Montreal presented a hierarchical neural language model (pages 246–252). Earlier neural language models scored every vocabulary word on each prediction, making training and recognition slow. Morin and Bengio instead placed words in a binary tree guided by WordNet semantic groupings, turning one vocabulary-wide probability step into a short series of two-way choices. On a 10,000-word Brown corpus benchmark, they reported roughly a 200-fold speed-up and a test perplexity (prediction uncertainty, lower is better) of 220.7—beating an interpolated three-word counting baseline (268.7) while trailing a flat neural model (195.3).

## Why it matters
Later called hierarchical softmax, this binary-tree output design broke the vocabulary bottleneck for neural language models, shaping learned word trees and fast word-embedding tools like Word2Vec.
