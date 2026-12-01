---
title: "Vambo AI releases MORENA"
date: 2026-09-18
date_precision: day
lab: "Vambo AI"
kind: model
open_weights: true
about_me: false
short: "Vambo AI releases MORENA, a language-model family built around twelve African languages."
sources:
  - url: https://huggingface.co/vamboai/morena-1.5b-base
    title: "MORENA 1.5B base model card"
    primary: true
---

## What happened

Vambo AI released MORENA, including a 1.5-billion-parameter base model trained from scratch for twelve African languages, alongside English, French and code. The family also includes an instruction-tuned version for conversation and translation, and smaller 0.5-billion- and 0.2-billion-parameter models. The weights use Apache 2.0; the training corpus was not released with them.

## Why it matters

A vocabulary trained on the target language mixture gives these languages a dedicated starting point for further training. The base model offers researchers an alternative to adapting a model whose vocabulary was built primarily for other languages.
