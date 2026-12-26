---
title: "NewsLabs Leaderboard evaluates language models on journalistic work"
date: 2026-12-18
date_precision: day
lab: "NewsLabs Research"
kind: research
about_me: false
short: "NewsLabs Research publishes the NewsLabs Leaderboard methodology, benchmarking LLMs on real editorial writing requests across six journalism criteria."
sources:
  - url: https://arxiv.org/abs/2612.30496
    title: "The NewsLabs Leaderboard: Evaluating Language Models on the Work of Journalists (arXiv)"
    primary: true
---

## What happened
On December 18, 2026, NewsLabs Research authors Bruno Nađ, Paulo Sankovic, and Ivan Mužić posted "The NewsLabs Leaderboard: Evaluating Language Models on the Work of Journalists" (`arXiv:2612.30496`). Instead of synthetic prompts, the benchmark replays real editor requests captured from the NewsLabs writing product—each paired with its sources, target structure, length, and newsroom house style—across six check areas: facts, quotes, links, structure, length, and style. Verification runs in three stages: automated rules for countable checks, a model-based judge that cites supporting source sentences for short passages, and human review confirming or dismissing every flagged error. A story passes only with zero confirmed errors, reported alongside latency and a separate parliamentary-debate transcription track scored by word error rate, illustrated on ten model setups from six makers.

## Why it matters
Evaluating models on replayed editorial requests with human error confirmation gives newsrooms a realistic benchmark beyond general-purpose leaderboards.
