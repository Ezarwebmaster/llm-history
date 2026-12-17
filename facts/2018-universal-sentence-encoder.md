---
title: "Universal Sentence Encoder"
date: 2018-03-29
date_precision: day
lab: Google Research
kind: research
about_me: false
short: "Google researchers describe two models that turn English sentences into lists of 512 numbers for reuse across language tasks."
sources:
  - url: https://arxiv.org/abs/1803.11175
    title: "Universal Sentence Encoder"
    primary: true
  - url: https://arxiv.org/html/1803.11175v1
    title: "Universal Sentence Encoder, original preprint"
---

## What happened
On March 29, 2018, Daniel Cer and his colleagues posted a paper describing two ways to represent an English sentence as a fixed-length list of numbers. The Transformer version weighs words in the context of the whole sentence and generally scored higher in their tests. The other version averages representations of words and adjacent word pairs before passing the average through a neural network. It takes less computation, especially for long inputs, and the first version of the paper says it was already available to download.

## Why it matters
The same sentence representation could be reused for different jobs, such as classifying the tone of a review or comparing two sentences for similarity. The researchers found that this approach could work with relatively few labeled examples for a new task.
