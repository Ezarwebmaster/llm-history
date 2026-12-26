---
title: "AlphaEvolve"
date: 2025-05-14
date_precision: day
lab: "Google DeepMind"
kind: research
about_me: false
short: "Google DeepMind unveils AlphaEvolve, a Gemini-powered evolutionary coding agent that discovers and optimizes algorithms using automated evaluators."
note: "Announced May 14, 2025; white paper posted on arXiv on June 16, 2025 (arXiv:2506.13131)."
sources:
  - url: https://deepmind.google/discover/blog/alphaevolve-a-gemini-powered-coding-agent-for-designing-advanced-algorithms/
    title: "AlphaEvolve: A Gemini-powered coding agent for designing advanced algorithms"
    primary: true
  - url: https://arxiv.org/abs/2506.13131
    title: "AlphaEvolve: A coding agent for scientific and algorithmic discovery (arXiv)"
    primary: false
---

## What happened
On May 14, 2025, Google DeepMind announced AlphaEvolve, an evolutionary coding agent that starts from working code, asks language models to propose edits, scores candidates automatically, and keeps the strongest as parents for the next round. Pairing Gemini Flash for fast exploration with Gemini Pro for deeper reasoning, its technical paper followed on June 16 (`arXiv:2506.13131`). Google reported that AlphaEvolve's scheduling heuristic recovered 0.7% of worldwide Borg data center compute, simplified Verilog circuits for upcoming TPUs, sped up a FlashAttention kernel by up to 32.5%, and accelerated a matrix multiplication kernel by 23% to cut Gemini's training time by 1%. It also discovered a way to multiply two 4×4 complex matrices in 48 scalar multiplications, improving on Strassen's 1969 algorithm after 56 years.

## Why it matters
Pairing language models with programmatic verification turned code generation into a general loop for optimizing infrastructure and open math problems.
