---
title: "LaLanD combines diffusion and recurrence for long text"
date: 2026-12-03
date_precision: day
lab: "Zhang and collaborators"
kind: research
about_me: false
short: "Researchers propose LaLanD, a language model that refines masked text using information from both directions."
sources:
  - url: https://arxiv.org/abs/2612.05460
    title: "Solving One Problem with Another: Linear-Cost Diffusion for Long-Context Language Modeling"
    primary: true
---

## What happened
The researchers presented a model that repeatedly predicts missing tokens, combining information from forward and backward passes through the text. They reported results on language modeling and long-context tasks against selected alternatives.

## Why it matters
The study investigates an alternative to generating text strictly from left to right, while using fixed-size recurrent states to process longer sequences.
