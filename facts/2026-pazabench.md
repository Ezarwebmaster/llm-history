---
title: "PazaBench"
date: 2026-11-23
date_precision: day
lab: "Microsoft Research Africa"
kind: research
about_me: false
short: "Microsoft Research Africa introduces PazaBench, evaluating 52 speech recognition models across 39 African languages and three architectural paradigms."
sources:
  - url: https://arxiv.org/abs/2611.31578
    title: "PazaBench: Large-Scale ASR Benchmark for Low-Resource Languages in Africa (arXiv:2611.31578)"
    primary: true
  - url: https://huggingface.co/spaces/microsoft/paza-bench
    title: "PazaBench Leaderboard on Hugging Face"
    primary: false
---

## What happened
On November 23, 2026, researchers at Microsoft Research Africa's Nairobi lab posted PazaBench (`arXiv:2611.31578`, accepted at Deep Learning Indaba 2026) alongside a public Hugging Face leaderboard. The benchmark harmonizes six public speech datasets into one reproducible evaluation pipeline covering 39 African languages. It evaluates 52 automatic speech recognition models spanning encoder-only, encoder-decoder, and language-model-integrated speech architectures on word error rate, character error rate (useful for morphologically complex words), and inverse real-time factor—how fast a system transcribes relative to audio duration—while analyzing performance variance across language families.

## Why it matters
Low-resource African languages are underrepresented in mainstream speech benchmarks. PazaBench provides standardized accuracy-efficiency comparisons across model architectures so practitioners can weigh transcription quality against speed for resource-constrained deployment.
