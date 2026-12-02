---
title: "BigBird: sparse attention for longer texts"
date: 2020-07-28
date_precision: day
lab: "Google Research"
kind: research
about_me: false
short: "Google researchers post BigBird, a sparse attention method that lets transformers handle much longer texts at linear rather than quadratic cost."
sources:
  - url: https://research.google/pubs/big-bird-transformers-for-longer-sequences/
    title: "Big Bird: Transformers for Longer Sequences (Google Research)"
    primary: true
  - url: https://arxiv.org/abs/2007.14062
    title: "Big Bird: Transformers for Longer Sequences (arXiv)"
---

## What happened
On July 28, 2020, Google researchers posted "Big Bird: Transformers for Longer Sequences" on arXiv. Standard transformer attention compares every word with every other word, so its cost grows with the square of the text length. BigBird is a sparse attention mechanism: each word attends to a limited set of others instead of to all of them, which the authors say reduces the quadratic dependency to linear. The paper was published at NeurIPS in 2020.

## Why it matters
Full attention kept early transformers to short passages. BigBird showed that a sparse pattern could let them read long documents at a lower cost.
