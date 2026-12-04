---
title: "SubQ Savant"
date: 2026-12-02
date_precision: day
lab: "Subquadratic"
kind: model
open_weights: false
about_me: false
short: "Subquadratic launches SubQ Savant 1.4, a proprietary reasoning model with a 4M-token context window built on sparse attention."
specs:
  context: "4M tokens"
sources:
  - url: https://subq.ai/introducing-subq-savant
    title: "Introducing SubQ Savant"
    primary: true
  - url: https://docs.subq.ai/
    title: "SubQ Documentation"
---

## What happened
On December 2, 2026, Subquadratic released SubQ Savant (`subq-savant-1.4`) via an OpenAI-compatible API. The model supports a 4-million-token combined input and output context window using sparse attention—a design that evaluates only selected token interactions instead of comparing every pair of tokens, keeping compute per token uniform as inputs grow. Subquadratic reports scores of 92.6% on RULER at 4 million tokens, 84.5% on AA-LCR, 68% on LongBench V2, 66.4% on DeepSWE, and 52.2% on Fin-RATE.

## Why it matters
Standard dense attention scales quadratically with sequence length, making multi-million-token inputs slow and expensive. Linear-scaling sparse attention lets a single prompt hold entire code repositories, multi-year financial filings, or long agent histories without splitting text into retrieved chunks.
