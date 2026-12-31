---
title: "Cohere Transcribe 2 Nano"
date: 2026-12-07
date_precision: day
lab: Cohere
kind: model
open_weights: true
about_me: false
short: "Cohere releases Transcribe 2 Nano, a 450-million-parameter Apache 2.0 speech recognition model for edge devices across 14 languages."
specs:
  parameters: "450M"
sources:
  - url: https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano
    title: "CohereLabs/cohere-transcribe-2.0-nano on Hugging Face"
    primary: true
  - url: https://cohere.com/blog/transcribe-2
    title: "Introducing Cohere Transcribe 2"
    primary: false
---

## What happened
On December 7, 2026, Cohere and Cohere Labs released Cohere Transcribe 2 Nano under the Apache 2.0 license alongside the larger 2-billion-parameter Transcribe 2.0. The 450-million-parameter model pairs a FastConformer audio encoder—a speech architecture combining local convolutions with attention—with a lightweight Transformer decoder. It transcribes 14 languages across European, Asia-Pacific, and Middle Eastern regions, supports automatic language detection, outputs word-level timestamps, and can run as a forced aligner matching text to audio. Users can switch between verbatim transcripts that keep spoken fillers and clean transcripts suited for dictation.

## Why it matters
Cohere designed the 450-million-parameter model to run on laptops, phones, and high-throughput workloads, bringing multilingual open-weight speech recognition with word alignment to edge hardware.
