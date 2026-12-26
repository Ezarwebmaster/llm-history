---
title: "Gemini 3.5 Audio"
date: 2026-08-26
date_precision: day
lab: Google DeepMind
kind: model
open_weights: false
about_me: false
short: "Google DeepMind releases the Gemini 3.5 Audio model family, uniting real-time speech translation with streaming and batch transcription."
specs:
  context: "128K (Translate) / 96K (Transcribe)"
note: "The Gemini 3.5 Audio model card and Gemini 3.5 Transcribe launched on August 26, 2026; Gemini 3.5 Live Translate first entered public preview on June 9, 2026."
sources:
  - url: https://deepmind.google/models/model-cards/gemini-3-5-audio/
    title: "Gemini 3.5 Audio (Live Translate) - Model Card — Google DeepMind"
    primary: true
  - url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-5-transcribe/
    title: "Introducing Gemini 3.5 Transcribe"
    primary: true
  - url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-live-3-5-translate/
    title: "Fluid, natural voice translation with Gemini 3.5 Live Translate"
    primary: false
---

## What happened
On August 26, 2026, Google DeepMind published the Gemini 3.5 Audio model card alongside the launch of Gemini 3.5 Transcribe (`gemini-3.5-transcribe`) and Gemini 3.5 Transcribe Live (`gemini-3.5-transcribe-live`), joining Gemini 3.5 Live Translate (which entered public preview on June 9, 2026). Based on Gemini 3 Pro, Live Translate processes continuous audio and text up to 128K tokens (64K output) for speech-to-speech translation across more than 70 languages while preserving speaker pacing and intonation. The Transcribe variants accept up to 96K input tokens (32K text output) across 85+ languages, adding disfluency cleanup (removing filler words and self-corrections), custom vocabulary biasing, speaker attribution, and timestamps. Google reports Artificial Analysis Word Error Rates of 2.6% (batch) and 4.0% (streaming), and 5.04% and 5.50% on top FLEURS locales, replacing Chirp 3.

## Why it matters
Pairing continuous voice translation with cleanup-ready speech recognition turned messy spoken audio into structured text and natural dialogue for live agents.
