---
title: "Gemini Transcribe 1"
date: 2026-12-10
date_precision: day
lab: Google DeepMind
kind: model
open_weights: false
about_me: false
short: "Google DeepMind releases Gemini Transcribe 1, a dedicated long-form speech transcription model adapted from Gemini 3 Pro for audio files up to 8 hours."
specs:
  context: "1M input / 256K output tokens"
note: "Released alongside the real-time streaming sibling Gemini Transcribe Live 1; Gemini Transcribe 1 itself handles pre-recorded audio inputs (including audio tracks extracted for YouTube captions) rather than raw video frames."
sources:
  - url: https://deepmind.google/models/model-cards/gemini-transcribe-1-gemini-transcribe-live-1/
    title: "Gemini Transcribe 1 and Gemini Transcribe Live 1 - Model Card"
    primary: true
---

## What happened
On December 10, 2026, Google DeepMind launched Gemini Transcribe 1 (`gemini-transcribe-1`) alongside its streaming sibling, Gemini Transcribe Live 1. Adapted from Gemini 3 Pro for pre-recorded audio transcription, it handles files up to 8 hours long within a 1-million-token input window and outputs up to 256K tokens across 93 languages. It produces word-level timestamps (start and end times per word), speaker diarization (labeling who spoke each turn) for up to 8 speakers on recordings under 15 minutes, up to 1,000 custom vocabulary terms, and cleanup options to drop filler words. Google rolled it out across the Gemini API, AI Studio, Cloud, the Gemini app, and YouTube automatic captions.

## Why it matters
Dedicated batch transcription lets long-form audio and captioning pipelines prioritize timestamps, speaker labels, and custom vocabulary over open-ended generation.
