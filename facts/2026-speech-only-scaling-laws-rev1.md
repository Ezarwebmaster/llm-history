---
title: "Scaling Laws for Speech-Only Language Models"
date: 2026-12-15
date_precision: day
lab: "Apple & University of Cambridge"
kind: research
about_me: false
replaces: 2026-speech-only-scaling-laws
short: "Researchers measure how speech-only language models scale across 50+ training runs, finding they demand far more compute than text models for similar accuracy."
sources:
  - url: https://arxiv.org/abs/2612.24604
    title: "Scaling Laws for Speech-Only Language Models (arXiv)"
    primary: true
---

## What happened
On December 15, 2026, Adel Moumen of the University of Cambridge and collaborators at Apple posted a study measuring how speech-only language models—which predict discrete audio tokens without text supervision—improve as model size and training data grow. Comparing more than 50 models trained from scratch at equal compute budgets on speech from a 7-million-hour corpus, they found that validation loss reliably tracks linguistic, vocal, and acoustic quality. Compute-optimal scaling favored parameter count over training data (growing with compute exponents of 0.70 for model size versus 0.34 for token count). Training compute-optimal models up to 7 billion parameters matched predicted loss within 0.25% error, while reaching the linguistic accuracy of transcript-trained text models took orders of magnitude more compute.

## Why it matters
The study gives practical scaling recipes for audio-native models and measures the compute gap between learning language directly from speech tokens versus written text.
