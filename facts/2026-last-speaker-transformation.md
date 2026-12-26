---
title: "CUHK-Shenzhen and Transsion propose LAST for cross-lingual speech"
date: 2026-12-22
date_precision: day
lab: "CUHK-Shenzhen & Transsion"
kind: research
about_me: false
short: "Researchers propose LAST, a self-supervised speech framework that unifies voice conversion and speaker anonymization across unseen languages."
sources:
  - url: https://arxiv.org/abs/2612.37696
    title: "LAST: Towards Unifying Voice Conversion and Speaker Anonymization Across Languages (arXiv)"
    primary: true
---

## What happened
On December 22, 2026, researchers at The Chinese University of Hong Kong, Shenzhen and Shenzhen Transsion Holdings posted "LAST: Towards Unifying Voice Conversion and Speaker Anonymization Across Languages" on arXiv (accepted to AAAI 2027). Voice conversion changes a recording to match a target speaker, while speaker anonymization removes the original speaker's identity for privacy. Existing voice-conversion systems can leak source-speaker traits under forensic tests, while heavy anonymization methods often overfit to training languages. LAST (Language-Agnostic Speaker Transformation) frames both tasks as a self-supervised reconstruction problem, applying distribution-preserving rotations and reflections to speaker embeddings so the decoder suppresses source-speaker cues without relying on language-specific features. The authors report reduced identity leakage and preserved intelligibility on unseen languages.

## Why it matters
Unifying privacy-preserving anonymization and voice conversion in a language-agnostic model addresses multilingual leakage risks as speech-generation tools expand globally.
