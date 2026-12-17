---
title: "Engram gives language models a lookup table for familiar phrases"
date: 2026-01-12
date_precision: day
lab: DeepSeek-AI and Peking University
kind: research
about_me: false
short: "Engram lets a language model look up short sequences of text and use the surrounding context to decide how much to rely on the result."
sources:
  - url: https://arxiv.org/abs/2601.07372
    title: "Conditional Memory via Scalable Lookup: A New Axis of Sparsity for Large Language Models"
    primary: true
  - url: https://arxiv.org/pdf/2601.07372v1
    title: "Original Engram paper, Figure 1 and experiments"
---

## What happened
Xin Cheng and colleagues posted a paper describing Engram. Their example uses the name “Alexander the Great.” As the model reads the last word, it can retrieve learned information for both “the Great” and “Alexander the Great.” The sentence so far helps it decide how much of that information to use.

## Why it matters
A shortcut for recognizing familiar phrases might seem useful mainly for recalling facts. The researchers also saw gains on programming tasks. They reported a three-point improvement on HumanEval, a test of writing code, compared with a model matched for size and computation.
