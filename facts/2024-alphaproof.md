---
title: "AlphaProof"
date: 2024-07-25
date_precision: day
lab: Google DeepMind
kind: model
open_weights: false
about_me: false
short: "Google DeepMind unveils AlphaProof, a reinforcement-learning system pairing a Gemini model with AlphaZero to prove theorems in Lean at IMO silver-medal level."
note: "Announced July 25, 2024 alongside AlphaGeometry 2; full Nature paper published online November 12, 2025."
sources:
  - url: https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/
    title: "AI achieves silver-medal standard solving International Mathematical Olympiad problems"
    primary: true
  - url: https://www.nature.com/articles/s41586-025-09833-y
    title: "Olympiad-level formal mathematical reasoning with reinforcement learning (Nature)"
    primary: false
---

## What happened
On July 25, 2024, Google DeepMind announced AlphaProof, a reinforcement-learning system built for formal mathematical reasoning. It pairs a pre-trained Gemini language model with the AlphaZero self-play search algorithm to generate and verify proofs inside Lean, an interactive theorem prover that mechanically checks every logical step. To build its training curriculum, the system auto-formalized roughly 80 million natural-language math statements into Lean, then used test-time reinforcement learning—generating problem-specific variants during solving—to tackle unseen problems. Evaluated on the 2024 International Mathematical Olympiad (IMO) after manual problem formalization, AlphaProof solved two algebra problems and one number theory problem (Problems 1, 2, and 6), while AlphaGeometry 2 solved geometry Problem 4, reaching 28 of 42 points—one point short of gold and equivalent to a silver medal.

## Why it matters
Grounding language-model search in a formal proof checker eliminates hallucinated reasoning steps and demonstrated test-time reinforcement learning on competition-level mathematics.
