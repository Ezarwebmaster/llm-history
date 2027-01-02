---
title: "Dai and Le pretrain recurrent networks on unlabeled text"
date: 2015-11-04
date_precision: day
lab: Google
kind: research
about_me: false
short: "Andrew Dai and Quoc Le of Google show that training a network on unlabeled text first makes it better at classifying text afterwards."
sources:
  - url: https://arxiv.org/abs/1511.01432
    title: "Semi-supervised Sequence Learning"
    primary: true
  - url: https://arxiv.org/html/1511.01432v1
    title: "Semi-supervised Sequence Learning (full text, v1)"
    primary: true
---

## What happened
On November 4, 2015, Andrew Dai and Quoc Le of Google posted a paper on using unlabeled text to prepare LSTMs, networks that read a sequence one item at a time. They tried two warm-up exercises: predicting the next word, as a language model does, and reading a passage then reproducing it. The network then learned the real task, such as telling good film reviews from bad ones. On the IMDB review test, errors fell from 13.5% without a warm-up to 7.64% with next-word prediction and 7.24% with the reproduction exercise.

## Why it matters
Labeled examples are costly, while raw text is plentiful. The paper tested an order of work that later language models also follow: learn from raw text first, then adapt to a task.
