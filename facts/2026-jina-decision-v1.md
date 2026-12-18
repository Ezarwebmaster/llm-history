---
title: "jina-decision-v1 scores choices without generating an answer"
date: 2026-12-15
date_precision: day
lab: Jina AI
kind: research
about_me: false
short: "Researchers present jina-decision-v1, a language model adapted to score fixed choices."
sources:
  - url: https://arxiv.org/abs/2612.23866
    title: "jina-decision-v1: Efficient Decisions from a Token the Language Model Never Generates"
    primary: true
---

## What happened
The authors presented a system that takes text and closed questions and scores the offered answers, without generating an answer as text. They adapted Gemma 4 and also assembled a security decision benchmark.

## Why it matters
Many software workflows need a choice from a fixed set, such as whether an agent may use a tool. Scoring the options directly offers another way to make such decisions.
