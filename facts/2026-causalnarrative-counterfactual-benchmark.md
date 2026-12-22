---
title: "CausalNarrative tests whether causal reasoning transfers from rules to stories"
date: 2026-12-04
date_precision: day
lab: "Sun Yat-sen University"
kind: research
about_me: false
short: "Sun Yat-sen University researchers introduce CausalNarrative, showing LLM counterfactual accuracy drops sharply when explicit rules are rewritten as stories."
sources:
  - url: https://arxiv.org/abs/2612.07472
    title: "CausalNarrative: Benchmarking Counterfactual Reasoning in Large Language Models with Corresponding Rules and Narratives"
    primary: true
---

## What happened
On December 4, 2026, Bowen Deng, Jingyu Yang, and Daifeng Li at Sun Yat-sen University posted CausalNarrative, a benchmark testing counterfactual reasoning—judging what would happen if an earlier condition had changed. They built 1,000 problems from structural causal models, mathematical graphs of cause-and-effect rules solved by exact enumeration, pairing each problem's explicit rule text with three natural stories (4,000 texts total; human review found 92.17% of 600 sampled stories preserved the source answer). Across three large language models and three runs, mean accuracy fell from 97.38% on explicit rules to 32.46% on narratives, while lengthened rule texts kept 97.01%.

## Why it matters
High scores on formal rule benchmarks do not guarantee that a language model can apply the same causal reasoning when relationships are embedded in everyday prose.
