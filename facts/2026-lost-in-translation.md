---
title: "Lost in Translation tests whether meaning survives a round trip"
date: 2026-04-14
date_precision: day
lab: Skorobogat, Prabhu and Bethge
kind: research
about_me: false
short: "Researchers tested multilingual models by translating passages into another language and back, then checking how much meaning survived."
sources:
  - url: https://arxiv.org/abs/2604.12911
    title: "Round-Trip Translation Reveals What Frontier Multilingual Benchmarks Miss"
    primary: true
---

## What happened
Ronald Skorobogat, Ameya Prabhu and Matthias Bethge introduced Lost in Translation. Their test compares the meaning of the original passage with the text that comes back. The authors reported that model rankings on their test closely tracked user ratings on LMArena.

## Why it matters
A model can earn a better score on a math question in another language simply by getting better at math. The round trip gives researchers a way to look for changes in meaning without asking a human translator to supply a reference answer for each passage.
