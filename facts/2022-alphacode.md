---
title: "AlphaCode"
date: 2022-02-02
date_precision: day
lab: DeepMind
kind: model
open_weights: false
about_me: false
specs:
  parameters: "Up to 41.1B"
short: "DeepMind introduces AlphaCode, a Transformer code-generation system reaching median human rank in Codeforces programming contests."
sources:
  - url: https://deepmind.google/discover/blog/competitive-programming-with-alphacode/
    title: "Competitive programming with AlphaCode (DeepMind)"
    primary: true
  - url: https://arxiv.org/abs/2203.07814
    title: "Competition-Level Code Generation with AlphaCode (arXiv)"
    primary: false
  - url: https://github.com/google-deepmind/code_contests
    title: "google-deepmind/code_contests (GitHub)"
    primary: false
---

## What happened
On February 2, 2022, DeepMind unveiled AlphaCode (followed by its arXiv preprint in March 2022 and *Science* paper in December 2022), a system built to solve unseen competitive programming problems from natural language descriptions. AlphaCode trains encoder-decoder Transformers—neural networks that read problem text and generate code—scaling up to 41.1 billion parameters on GitHub code and fine-tuning on CodeContests, a dataset DeepMind released on GitHub. At test time, it samples up to one million candidate programs per problem, runs them against example test cases to discard failing code, clusters remaining programs by execution output, and picks at most ten submissions. Across ten simulated Codeforces contests with over 5,000 participants, AlphaCode ranked in the top 54.3% on average while keeping model weights closed.

## Why it matters
AlphaCode showed that large-scale sampling paired with execution filtering and behavioral clustering lets language models tackle multi-step algorithmic reasoning at a competitive human level.
