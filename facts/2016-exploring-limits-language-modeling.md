---
title: "Exploring the Limits of Language Modeling"
date: 2016-02-07
date_precision: day
lab: "Google"
kind: research
about_me: false
short: "Google researchers push recurrent neural network language models to new records on the One Billion Word Benchmark."
note: "arXiv lists the submission date as February 7, 2016 (v1); the authors' names and affiliations are taken from the same arXiv page."
sources:
  - url: https://arxiv.org/abs/1602.02410
    title: "Exploring the Limits of Language Modeling (arXiv:1602.02410)"
    primary: true
---

## What happened
On February 7, 2016, Rafal Jozefowicz, Oriol Vinyals, Mike Schuster, Noam Shazeer and Yonghui Wu of Google posted a study of recurrent neural networks, which read text one word at a time, for large-scale language modeling. A language model predicts how text continues, and perplexity, a measure of prediction error where lower is better, is the usual score. They tested character-level convolutional networks and long short-term memory (LSTM) networks on the One Billion Word Benchmark. Their best single model cut the previous perplexity record from 51.3 to 30.0 while using about 20 times fewer parameters, and an ensemble of models lowered it from 41.0 to 23.7. They released the models for other researchers.

## Why it matters
The study showed that careful architecture choices and very large text corpora could sharply improve language models built on recurrent networks. The released models gave other researchers a strong starting point.
