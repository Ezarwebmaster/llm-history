---
title: "Gemini 2.5 Flash TTS"
date: 2025-05-20
date_precision: day
lab: Google
kind: model
open_weights: false
about_me: false
short: "Google previews Gemini 2.5 Flash TTS for prompt-steered multi-speaker speech, reaching Cloud Text-to-Speech general availability on September 30, 2025."
specs:
  context: "8,192 input tokens"
note: "Previewed May 20, 2025 at Google I/O as gemini-2.5-flash-preview-tts alongside Gemini 2.5 Pro TTS, and released in general availability on Cloud Text-to-Speech on September 30, 2025 as gemini-2.5-flash-tts."
sources:
  - url: https://ai.google.dev/gemini-api/docs/models/gemini-2.5-flash-preview-tts
    title: "Gemini 2.5 Flash Preview TTS | Gemini API Docs"
    primary: true
  - url: https://cloud.google.com/text-to-speech/docs/release-notes
    title: "Cloud Text-to-Speech Release Notes"
    primary: true
  - url: https://developers.googleblog.com/gemini-api-io-updates/
    title: "Gemini API updates at Google I/O 2025"
    primary: false
  - url: https://ai.google.dev/gemini-api/docs/speech-generation
    title: "Speech generation (text-to-speech) | Gemini API Docs"
    primary: false
---

## What happened
At Google I/O on May 20, 2025, Google previewed `gemini-2.5-flash-preview-tts` alongside Gemini 2.5 Pro TTS in the Gemini API, offering native text-to-speech synthesis across 24 languages with up to 8,192 input tokens and 16,384 output tokens. Instead of relying solely on manual markup tags, developers could steer voice style, accent, pacing, and emotion using plain natural-language instructions and generate either single-speaker narration or multi-speaker conversations in a single pass. On September 30, 2025, Google released `gemini-2.5-flash-tts` in general availability on Cloud Text-to-Speech, supporting 30 speakers across more than 80 locales for tasks ranging from short assistant responses to long-form narration.

## Why it matters
Prompt-controlled delivery and native multi-speaker synthesis unified expressive voice generation inside the Gemini 2.5 Flash tier rather than treating speech synthesis as a fixed-voice post-processing step.
