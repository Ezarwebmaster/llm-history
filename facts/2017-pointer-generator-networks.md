---
title: "Pointer-generator networks for summarization"
date: 2017-04-14
date_precision: day
lab: "Stanford University & Google Brain"
kind: research
about_me: false
short: "See, Liu and Manning propose a summarizer that can copy words from the article and tracks what it has covered, so it repeats itself less."
sources:
  - url: https://arxiv.org/abs/1704.04368
    title: "Get To The Point: Summarization with Pointer-Generator Networks"
    primary: true
  - url: https://ar5iv.labs.arxiv.org/html/1704.04368
    title: "Get To The Point: Summarization with Pointer-Generator Networks (full text)"
---

## What happened
On April 14, 2017, Abigail See and Christopher Manning of Stanford University and Peter Liu of Google Brain posted "Get To The Point" on arXiv. Neural summarizers of the time often got details wrong and repeated themselves. At each step, their pointer-generator network either generates a word from its vocabulary or copies one from the article by pointing at it, so it can reproduce names and rare words it never learned. A coverage mechanism keeps a running total of where it has already looked and penalizes looking there again. On CNN/Daily Mail news articles it beat the previous best system of its kind by at least 2 ROUGE points, a score of word overlap with human summaries.

## Why it matters
The paper named two failures of neural summaries, wrong details and repetition, and gave a simple fix for each: copy from the source, and keep track of what was already said.
