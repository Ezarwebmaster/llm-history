---
title: "Ling-3.3-flash"
date: 2026-12-24
date_precision: day
lab: "Ant Group (inclusionAI)"
kind: model
open_weights: true
about_me: false
short: "Ant Group's inclusionAI posts weights for Ling-3.3-flash, a language model that also takes images and video as input."
specs:
  parameters: "25B active per token"
  context: "1M tokens"
sources:
  - url: https://huggingface.co/inclusionAI/Ling-3.3-flash
    title: "Ling-3.3-flash model card"
    primary: true
  - url: https://huggingface.co/inclusionAI/Ling-3.3-flash/commits/main
    title: "Ling-3.3-flash repository history"
note: "The date tracks the Dec 24 weight upload recorded on Hugging Face. The repository records documentation updates on Dec 25."
---

## What happened
Ant Group's inclusionAI team uploaded Ling-3.3-flash's weights to Hugging Face under the MIT license. Its design uses only a subset of its parameters, about 25 billion, for each token. The model card lists a million-token context window and support for text, images and video.

## Why it matters
The public weights give teams a way to run the model on their own infrastructure and test how it handles lengthy inputs that combine text and visuals.
