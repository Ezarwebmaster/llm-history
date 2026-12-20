---
title: "Adaptive input representations improve neural language modeling"
date: 2018-09-28
date_precision: day
lab: Facebook AI Research
kind: research
about_me: false
replaces: 2018-adaptive-input-language-modeling
short: "Baevski and Auli introduce frequency-scaled input word embeddings that cut parameter counts and speed up neural language-model training."
sources:
  - url: https://arxiv.org/abs/1809.10853v1
    title: "Adaptive Input Representations for Neural Language Modeling (arXiv:1809.10853v1)"
    primary: true
note: "The September 28, 2018 v1 preprint reported 20.51 test perplexity on WikiText-103 and 24.14 on the Billion Word benchmark; the February 22, 2019 v3 revision updated those results to 18.7 and 23.02."
---

## What happened
On September 28, 2018, Alexei Baevski and Michael Auli at Facebook AI Research posted a preprint introducing adaptive input representations, extending adaptive softmax—which gives common output words larger parameter vectors than rare words—to input word embeddings. Tying adaptive input embeddings with an adaptive softmax output cut input-and-output parameters by 61% on the Billion Word setup and trained more than twice as fast as character-input convolutional models. Using a self-attention language model, their initial September 28 preprint reported 20.51 test perplexity (a measure of prediction uncertainty where lower is better) on WikiText-103 and 24.14 on the Billion Word benchmark; their February 22, 2019 revision lowered those figures to 18.7 and 23.02.

## Why it matters
Giving frequent words more representation capacity than rare words reduced overfitting on uncommon vocabulary while making word-level Transformer language models faster and more parameter-efficient.
