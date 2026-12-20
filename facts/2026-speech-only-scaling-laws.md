---
title: "Scaling Laws for Speech-Only Language Models"
date: 2026-12-16
date_precision: day
lab: "Apple & University of Cambridge"
kind: research
about_me: false
short: "Researchers measure how speech-only language models scale across 50+ training runs, finding they demand far more compute than text models for similar accuracy."
sources:
  - url: https://arxiv.org/abs/2612.24604
    title: "Scaling Laws for Speech-Only Language Models (arXiv)"
    primary: true
---

## What happened
On December 16, 2026, Adel Moumen (University of Cambridge) and researchers at Apple posted a study measuring how speech-only language models—which predict discrete audio tokens without text supervision—improve as model size and training data grow. Using an IsoFLOP setup (comparing models at equal training compute) across more than 50 models trained from scratch on speech from a 7-million-hour corpus, they found validation loss reliably tracks linguistic, vocal, and acoustic quality. Optimal allocation favored model capacity over data ($N^* \propto C^{0.70}$ vs. $D^* \propto C^{0.34}$). Extrapolating to compute-optimal models up to 7 billion parameters predicted loss within 0.25% error, while matching text-model linguistic accuracy required orders of magnitude more compute.

## Why it matters
The findings give audio-native researchers practical scaling recipes and quantify the compute gap between learning language directly from raw speech tokens versus written text.
