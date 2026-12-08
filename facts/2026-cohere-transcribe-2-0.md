---
title: "Cohere Transcribe 2.0"
date: 2026-12-07
date_precision: day
lab: Cohere
kind: model
open_weights: true
about_me: false
short: "Cohere releases Transcribe 2.0, a 2-billion-parameter Apache 2.0 speech recognition model with language detection and word timestamps across 14 languages."
specs:
  parameters: "2B"
sources:
  - url: https://huggingface.co/CohereLabs/cohere-transcribe-2.0
    title: "CohereLabs/cohere-transcribe-2.0 on Hugging Face"
    primary: true
  - url: https://cohere.com/blog/transcribe-2
    title: "Introducing Cohere Transcribe 2"
    primary: false
---

## What happened
On December 7, 2026, Cohere and Cohere Labs released Cohere Transcribe 2.0 under the Apache 2.0 license alongside a 450-million-parameter Nano sibling. It uses a 2-billion-parameter Conformer encoder-decoder—a speech architecture pairing convolutional layers for local audio patterns with Transformer attention—to transcribe 14 European, Asia-Pacific, and Middle Eastern languages, folding Arabic directly into the main checkpoint. New capabilities over its March 2026 predecessor include automatic spoken-language detection, built-in word-level timestamps for audio alignment, and selectable verbatim or clean transcript modes. Cohere reported an average word error rate of 4.39% across seven public English benchmarks (and 4.97% across nine) on the Hugging Face Open ASR Leaderboard.

## Why it matters
Combining multilingual automatic detection, word alignment, and permissive open weights in one 2-billion-parameter model narrows the gap between open speech systems and commercial transcription APIs.
