---
title: "QVAC TranscribePsy2-0.6B"
date: 2026-12-10
date_precision: day
lab: QVAC
kind: model
open_weights: true
about_me: false
short: "QVAC releases a downloadable speech recognition model that transcribes 25 languages and runs on phones, laptops, and GPUs."
sources:
  - url: https://huggingface.co/blog/qvac/transcribepsy2
    title: "QVAC TranscribePsy2 release announcement"
    primary: true
  - url: https://huggingface.co/qvac/TranscribePsy2-0.6B
    title: "TranscribePsy2-0.6B model card"
---

## What happened

QVAC introduced TranscribePsy2-0.6B, a model that turns speech into text in 25 languages. It released builds for GPUs and smaller versions of the same model for phones and laptops. An optional cleanup mode removes features such as filler words from transcripts.

## Why it matters

A model that runs on a phone can transcribe audio locally. QVAC reports that its model made 17% fewer word errors than NVIDIA's Parakeet-TDT-0.6B-v3 on the multilingual track of the Open ASR Leaderboard.
