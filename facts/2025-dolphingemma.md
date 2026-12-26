---
title: "DolphinGemma"
date: 2025-04-14
date_precision: day
lab: Google
kind: model
about_me: false
specs:
  parameters: "~400M"
short: "Google, Georgia Tech, and the Wild Dolphin Project announce DolphinGemma, a ~400M-parameter Gemma audio model for studying dolphin vocalizations."
sources:
  - url: https://blog.google/technology/ai/dolphingemma/
    title: "DolphinGemma: How Google AI is helping decode dolphin communication (Google Blog)"
    primary: true
  - url: https://deepmind.google/models/gemma/dolphingemma/
    title: "DolphinGemma (Google DeepMind)"
    primary: true
---

## What happened
On April 14, 2025 (National Dolphin Day), Google, Georgia Tech researchers including Thad Starner, and Denise Herzing's Wild Dolphin Project announced DolphinGemma, an audio-in, audio-out foundation model of roughly 400 million parameters based on Google's Gemma architecture. Trained on decades of underwater recordings of wild Atlantic spotted dolphins in the Bahamas collected since 1985, it uses Google's SoundStream neural audio tokenizer—which turns continuous sound waves into discrete audio tokens—to find structure in clicks, whistles, and burst pulses and predict subsequent sounds. Compact enough to run on Google Pixel smartphones, it integrates with the team's CHAT underwater telemetry hardware (moving from Pixel 6 to Pixel 9 for the summer field season), with Google announcing plans to share DolphinGemma as an open model in summer 2025.

## Why it matters
Adapting a compact Gemma sequence model to marine bioacoustics extended language-model pretraining methods from human speech to non-human animal communication research.
