---
title: "Voxtral Mini Transcribe 3.1"
date: 2026-12-21
date_precision: day
lab: "Mistral AI"
kind: model
about_me: false
short: "Mistral AI releases Voxtral Mini Transcribe 3.1 in public preview, doubling its context window to 65,536 tokens and adding Cantonese across 54 languages."
specs:
  context: "65,536 tokens"
sources:
  - url: https://docs.mistral.ai/en/models/voxtral-mini-transcribe-3-1/
    title: "Voxtral Mini Transcribe 3.1 — Mistral Documentation"
    primary: true
---

## What happened
On December 21, 2026, Mistral AI launched Voxtral Mini Transcribe 3.1 (`voxtral-mini-transcribe-3-1`) in public preview as part of its Voxtral 3.1 audio family. Designed for offline batch speech-to-text, it covers 54 languages and dialects, adding Cantonese (`yue`) support while doubling the context window from 32K to 65,536 tokens. The model supports timestamps, speaker diarization (splitting a recording by who is speaking), named speaker references, multi-language candidate forcing, and context biasing for domain-specific vocabulary. It accepts long-audio files up to 2 GB via the Mistral API.

## Why it matters
Long-context batch transcription with diarization, speaker references, and vocabulary biasing lets developers process full meetings and call recordings in a single pass with fewer speaker mix-ups and term errors.
