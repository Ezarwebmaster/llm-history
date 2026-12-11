---
title: "Gradium Phonon TTS Expands to 15 Languages"
date: 2026-12-10
date_precision: day
lab: "Gradium"
kind: model
open_weights: true
about_me: false
short: "Gradium expands its on-device Phonon text-to-speech family to 15 languages, releasing 40M-parameter models for local CPU and browser synthesis."
specs:
  parameters: "40M"
sources:
  - url: https://huggingface.co/blog/phonon-15-languages
    title: "Phonon TTS now speaks 15 languages (Hugging Face Blog)"
    primary: true
  - url: https://huggingface.co/gradium/phonon-40m-multilingual
    title: "gradium/phonon-40m-multilingual on Hugging Face"
    primary: true
---

## What happened
On December 10, 2026, Gradium announced the expansion of Phonon, its on-device text-to-speech model family, from five initial languages (English, French, German, Spanish, and Portuguese) to 15 by adding Arabic, Dutch, Finnish, Hindi, Italian, Japanese, Korean, Norwegian, Polish, and Swedish. Each 40-million-parameter model pairs a causal transformer with a flow-matching head—generating audio iteratively in continuous space—and a Mimi decoder, packaging quantized weights around 75 MB under a non-commercial CC BY-NC 4.0 license alongside the open-source Rust runtime `ptts`. Gradium reports 35x real-time speed and 5 ms time to first audio on a single Apple M5 Pro core, and says native listeners preferred Phonon in 78% to 97% of blind votes across nine of the ten added languages.

## Why it matters
Compact speech models running offline on consumer CPUs and browsers reduce dependence on cloud voice APIs for multilingual local interfaces.
