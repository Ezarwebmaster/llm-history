---
title: "AlphaCode 2"
date: 2023-12-06
date_precision: day
lab: "Google DeepMind"
kind: model
open_weights: false
about_me: false
short: "Google DeepMind unveils AlphaCode 2, a Gemini Pro-powered coding system solving 43% of Codeforces problems and beating 85% of competitors."
sources:
  - url: https://storage.googleapis.com/deepmind-media/AlphaCode2/AlphaCode2_Tech_Report.pdf
    title: "AlphaCode 2 Technical Report (Google DeepMind)"
    primary: true
---

## What happened
On December 6, 2023, alongside the Gemini announcement, Google DeepMind published the AlphaCode 2 technical report. Rather than training a specialized Transformer from scratch as in the original AlphaCode, AlphaCode 2 fine-tunes Gemini Pro—a general multimodal foundation model—across both code generation and solution scoring. For each problem, the system generates up to one million candidate programs, filters out code failing sample tests, groups remaining programs into clusters with identical behavior, and uses a specialized Gemini-based scoring model to select up to ten final submissions. On evaluated Codeforces contests, AlphaCode 2 solved 43% of problems within ten attempts—1.7 times the original AlphaCode's 25% rate—and outperformed an estimated 85% of human participants, with model weights remaining closed.

## Why it matters
AlphaCode 2 demonstrated that adapting a general-purpose foundation model with large-scale test-time search, clustering, and learned reranking could decisively surpass custom coding architectures.
