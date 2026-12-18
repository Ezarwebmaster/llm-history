---
title: "Adaptive input representations improve neural language modeling"
date: 2018-09-28
date_precision: day
lab: Facebook AI Research
kind: research
about_me: false
short: "Baevski and Auli report frequency-scaled word embeddings that improve language-model accuracy and training speed."
sources:
  - url: https://arxiv.org/abs/1809.10853
    title: "Adaptive Input Representations for Neural Language Modeling"
    primary: true
---

## What happened
Alexei Baevski and Michael Auli introduced adaptive input embeddings, which give frequent words larger representations than rare words. On WikiText-103 their self-attention language model reached 18.7 test perplexity, and on the Billion Word benchmark it reached 23.02.

## Why it matters
The method showed that allocating more representation capacity to common words could improve language-model results while using parameters more efficiently.
