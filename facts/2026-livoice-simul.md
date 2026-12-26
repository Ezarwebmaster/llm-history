---
title: "LIVoice-Simul and FluentS2STBench"
date: 2026-12-16
date_precision: day
lab: "Tencent"
kind: model
open_weights: true
about_me: false
short: "Tencent releases LIVoice-Simul (0.6B and 4B), open-weight streaming speech-to-speech translation models, alongside the FluentS2STBench benchmark."
sources:
  - url: https://arxiv.org/abs/2612.26159
    title: "LIVoice-Simul Technical Report (arXiv)"
    primary: true
---

## What happened
On December 16, 2026, IEGG, Tencent researchers (Hao Guo, Wenqiang Liu, and 23 co-authors) posted the LIVoice-Simul report (`arXiv:2612.26159`), introducing open-weight end-to-end streaming models for simultaneous speech-to-speech translation: a 0.6B model for Chinese–English and a 4B model covering ten directions across Chinese, English, Japanese, and Korean. Both use a Thinker–Talker architecture separating translation from synthesis: the Thinker makes explicit read/write decisions, a gated bridge passes committed text and context, and a causal acoustic backend renders speech in the source speaker's voice. Alongside them, the authors introduced FluentS2STBench across 13 subsets of RealSI, ACL 60/60, and FLEURS, scoring excess silence with the Grammar-Aware Pause Score (GAP) in seconds per 100 non-whitespace characters.

## Why it matters
Measuring pause continuity alongside open-weight streaming models targets natural, low-latency live translation rather than offline accuracy alone.
