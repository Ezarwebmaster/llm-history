---
title: "Gemini 2.5 Pro TTS"
date: 2025-05-20
date_precision: day
lab: Google
kind: model
open_weights: false
about_me: false
short: "Google previews Gemini 2.5 Pro TTS for expressive high-fidelity speech synthesis, reaching Cloud Text-to-Speech general availability on September 30, 2025."
specs:
  context: "8,192 input tokens"
note: "Previewed May 20, 2025 at Google I/O as gemini-2.5-pro-preview-tts alongside Gemini 2.5 Flash TTS, and released in general availability on Cloud Text-to-Speech on September 30, 2025 as gemini-2.5-pro-tts."
sources:
  - url: https://ai.google.dev/gemini-api/docs/models/gemini-2.5-pro-preview-tts
    title: "Gemini 2.5 Pro text-to-speech | Gemini API Docs"
    primary: true
  - url: https://cloud.google.com/text-to-speech/docs/gemini-tts
    title: "Gemini-TTS | Cloud Text-to-Speech Documentation"
    primary: true
  - url: https://cloud.google.com/text-to-speech/docs/release-notes
    title: "Cloud Text-to-Speech Release Notes"
    primary: false
  - url: https://developers.googleblog.com/gemini-api-io-updates/
    title: "Gemini API updates at Google I/O 2025"
    primary: false
---

## What happened
At Google I/O on May 20, 2025, Google previewed `gemini-2.5-pro-preview-tts` in the Gemini API alongside its lighter sibling, Gemini 2.5 Flash TTS. Built on Gemini 2.5 Pro, the model converts text directly into expressive speech across more than 24 languages within an 8,192-token input limit and a 16,384-token audio output limit. Developers can steer tone, accent, pacing, and emotional delivery through plain natural-language style prompts and synthesize either single-speaker narration or multi-speaker dialogue with distinct voices in one pass. Google positions the Pro variant for higher-control creative workflows, audiobooks, podcasts, and long-form narration. On September 30, 2025, Google released `gemini-2.5-pro-tts` in general availability on Cloud Text-to-Speech, offering 30 speaker voices across more than 80 locales.

## Why it matters
Pairing Gemini 2.5 Pro's deeper context tracking with prompt-steered voice synthesis gave long-form narration expressive, multi-speaker control without manual speech markup.
