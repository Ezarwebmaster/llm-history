---
title: "Gemini 3.1 Flash TTS"
date: 2026-04-15
date_precision: day
lab: Google
kind: model
open_weights: false
about_me: false
short: "Google previews Gemini 3.1 Flash TTS, a text-to-speech model supporting inline audio tags, multi-speaker dialogue, and over 70 languages."
specs:
  context: "8,192 input, 16,384 output"
note: "Developer API docs list 8,192 input and 16,384 output tokens for gemini-3.1-flash-tts-preview, whereas the shared Gemini 3.1 Flash Audio model card lists up to 16K input and 32K output tokens."
sources:
  - url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-1-flash-tts/
    title: "Gemini 3.1 Flash TTS: the next generation of expressive AI speech"
    primary: true
  - url: https://deepmind.google/models/model-cards/gemini-3-1-flash-audio/
    title: "Gemini 3.1 Flash Audio (Flash Live & TTS) - Model Card"
    primary: true
  - url: https://ai.google.dev/gemini-api/docs/speech-generation
    title: "Speech generation (text-to-speech) | Gemini API Docs"
    primary: false
---

## What happened
On April 15, 2026, Google released Gemini 3.1 Flash TTS (`gemini-3.1-flash-tts-preview`) in preview across the Gemini API, Google AI Studio, and Vertex AI. Supporting more than 70 languages and 30 prebuilt voices for single- and multi-speaker generation, it lets developers direct pacing, tone, pauses, and emotion using plain-language style prompts alongside inline audio tags embedded directly inside the script. Every generated clip carries an imperceptible SynthID watermark (a digital marker for identifying AI-generated audio). Google reported a 1,211 Elo rating on the Artificial Analysis text-to-speech leaderboard, based on blind human listener comparisons.

## Why it matters
Inline audio tags gave developers sentence-level control over vocal delivery and timing inside a fast, multilingual speech model without switching to separate markup languages.
