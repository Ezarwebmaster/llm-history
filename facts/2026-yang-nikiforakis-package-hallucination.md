---
title: "Stony Brook study tracks package hallucination across 25 model releases"
date: 2026-12-17
date_precision: day
lab: Stony Brook University
kind: research
about_me: false
short: "Ruining Yang and Nick Nikiforakis test 25 language model releases and report that newer versions do not consistently invent fewer software packages."
sources:
  - url: https://arxiv.org/abs/2612.29676
    title: "Newer Models, Same Mistakes: Measuring Package Hallucination Across Successive Language Model Releases"
    primary: true
---

## What happened
On December 17, 2026, Stony Brook University researchers Ruining Yang and Nick Nikiforakis posted an arXiv study measuring whether successive language model updates invent fewer nonexistent software library names when generating code. After finding nine prior studies incomparable because their prompts and metrics differed, the authors evaluated 25 releases across six commercial and open-weight model families on identical prompts. Model upgrades did not consistently cut fabricated package names—within one family, one update raised the error rate on every prompt set before the next lowered it—and 241 invented names were registered on the Python Package Index (PyPI) only after a model produced them.

## Why it matters
Attackers can register a package name that a coding model invents and distribute malicious code when developers install it, showing that software supply-chain risks persist across newer model generations.
