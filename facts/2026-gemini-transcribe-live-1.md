---
title: "Gemini Transcribe Live 1"
date: 2026-12-10
date_precision: day
lab: Google DeepMind
kind: model
open_weights: false
about_me: false
short: "Google DeepMind releases Gemini Transcribe Live 1, a low-latency streaming speech transcription model adapted from Gemini 3 Pro for the Gemini Live API."
specs:
  context: "32K input / 8K output tokens"
note: "Launched December 10, 2026 alongside batch sibling Gemini Transcribe 1; live sessions omit speaker diarization and word-level timestamps."
sources:
  - url: https://ai.google.dev/gemini-api/docs/models/gemini-transcribe-live-1
    title: "Gemini Transcribe Live 1 | Gemini API"
    primary: true
  - url: https://deepmind.google/models/model-cards/gemini-transcribe-1-gemini-transcribe-live-1/
    title: "Gemini Transcribe 1 and Gemini Transcribe Live 1 - Model Card"
    primary: false
---

## What happened
On December 10, 2026, Google DeepMind launched Gemini Transcribe Live 1 (`gemini-transcribe-live-1`) alongside its batch sibling, Gemini Transcribe 1. Adapted from Gemini 3 Pro for real-time speech-to-text over bidirectional WebSockets in the Gemini Live API, it accepts raw 16-bit PCM mono audio at 8 kHz (telephony) or 16 kHz across 88 languages with automatic language detection and code-switching. Continuous streaming sessions run up to 10 minutes within a 32,768-token input window and an 8,192-token output limit. It emits interim and finalized text transcripts and supports up to 1,000 custom vocabulary terms and disfluency cleanup, while leaving speaker diarization and word-level timestamps to batch transcription.

## Why it matters
Separating real-time streaming recognition from long-form batch transcription gives voice agents and live telephony pipelines low-latency transcripts without waiting for complete recordings.
