---
title: "Kyutai Moshi"
date: 2024-07-03
date_precision: day
lab: "Kyutai"
kind: model
open_weights: true
about_me: false
short: "Kyutai introduces Moshi, a 7B speech-text foundation model that conducts real-time full-duplex spoken dialogue with 200 ms latency."
specs:
  parameters: "7B"
sources:
  - url: https://kyutai.org/blog/2024-07-03-meet-moshi/
    title: "Meet Moshi, the first real-time voice AI"
    primary: true
  - url: https://arxiv.org/abs/2410.00037
    title: "Moshi: a speech-text foundation model for real-time dialogue"
    primary: true
---

## What happened
On July 3, 2024, French AI research laboratory Kyutai unveiled Moshi in Paris, introducing a real-time full-duplex spoken foundation model. Built on a 7-billion-parameter text language model backbone called Helium and powered by the 24 kHz neural audio codec Mimi, Moshi models user audio and synthetic speech in parallel streams. By predicting time-aligned text tokens as an inner monologue before generating acoustic tokens, it achieves an end-to-end conversational latency of roughly 200 milliseconds and supports natural conversational interruptions and overlapping speech.

## Why it matters
Moshi demonstrated that direct speech-to-speech foundation models can replace multi-stage speech recognition, text processing, and speech synthesis pipelines while enabling natural low-latency full-duplex voice interaction.
