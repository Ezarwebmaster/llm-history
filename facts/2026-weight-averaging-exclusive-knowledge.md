---
title: "Weight averaging drops exclusive knowledge in merged LLMs"
date: 2026-12-18
date_precision: day
lab: "Beihang University"
kind: research
about_me: false
short: "Beihang University research shows weight-averaging fine-tuned LLMs can improve aggregate scores while erasing 33% to 49% of branch-exclusive facts."
sources:
  - url: https://arxiv.org/abs/2612.30467
    title: "Weight Averaging Silently Drops Exclusive Knowledge: Retention and Allocation in Language Model Merging (arXiv)"
    primary: true
---

## What happened
On December 18, 2026, Jinyu Tian of Beihang University posted a study showing that merging fine-tuned language models by averaging their weights can raise aggregate benchmark accuracy while quietly erasing facts learned by only one parent model. Across 1.5B to 8B parameter merges (including Llama-3-8B) and a controlled testbed named MergeWorld, equal-weight averaging lost 33% to 49% of branch-exclusive facts in fine-tuned checkpoints and retained 29% to 47% in MergeWorld. The paper traces this loss to weight dilution (halving each branch's update) and drift interference from sibling weights, noting that post-hoc methods such as TIES-merging struggle to recover singly stored facts, whereas splitting exposure budgets across branches before merging raises MergeWorld retention up to 69%–98%.

## Why it matters
The findings warn that aggregate benchmarks hide selective factual forgetting when practitioners merge specialized models without pre-merge exposure planning.
