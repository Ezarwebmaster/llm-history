---
title: "Gemini 4 Live Translate"
date: 2026-12-02
date_precision: day
lab: Google DeepMind
kind: model
open_weights: false
about_me: false
short: "Google DeepMind releases Gemini 4 Live Translate, a real-time speech-to-speech translation model covering over 70 languages with under-two-second startup."
specs:
  context: "16,384 input / 32,768 output tokens"
sources:
  - url: https://ai.google.dev/gemini-api/docs/live-api/live-translate
    title: "Live Translate | Gemini API Docs"
    primary: true
  - url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/
    title: "Introducing Gemini 4 Live and Gemini 4 Live Translate"
    primary: false
  - url: https://deepmind.google/models/model-cards/gemini-4-audio/
    title: "Gemini 4 Audio - Model Card"
    primary: false
note: "The Gemini Live API docs list a 16,384-token input limit and 32,768-token output limit for gemini-4-live-translate, whereas the shared Gemini 4 Audio model card lists 128K input and 64K output for the audio family; this entry keeps the model-specific API limits."
---

## What happened
On December 2, 2026, Google DeepMind released Gemini 4 Live Translate (`gemini-4-live-translate`) in Google AI Studio and the Gemini Live API alongside Gemini 4 Live, while rolling it out to Google Translate and Google Meet. Streaming audio over WebSockets (persistent two-way connections) for up to 60 minutes per session, it translates spoken input across more than 70 languages—over 4,900 language pairs—into speech and text transcripts. Google reports cutting initial startup delay roughly in half compared with Gemini 3.5 Live Translate, beginning output in under two seconds (1.83 seconds in its evaluations). Instant voice replication mirrors each speaker's tone, pitch, and pacing by default alongside improved speaker-echo handling, or developers can pick from over 2,000 preset voices.

## Why it matters
Sub-two-second startup and automatic voice matching bring continuous speech-to-speech interpretation closer to natural conversation without requiring headphones or manual turn-taking.
