---
title: "Gemini 3.1 Flash Live"
date: 2026-03-26
date_precision: day
lab: Google
kind: model
open_weights: false
about_me: false
short: "Google releases Gemini 3.1 Flash Live in preview for low-latency bidirectional voice and multimodal agents over the Gemini Live API."
specs:
  context: "128K input, 64K output"
sources:
  - url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-1-flash-live/
    title: "Gemini 3.1 Flash Live: Making audio AI more natural and reliable"
    primary: true
  - url: https://blog.google/innovation-and-ai/technology/developers-tools/build-with-gemini-3-1-flash-live/
    title: "Build real-time conversational agents with Gemini 3.1 Flash Live"
    primary: true
  - url: https://deepmind.google/models/model-cards/gemini-3-1-flash-audio/
    title: "Gemini 3.1 Flash Audio (Flash Live & TTS) - Model Card"
    primary: false
---

## What happened
On March 26, 2026, Google released Gemini 3.1 Flash Live (`gemini-3.1-flash-live-preview`), a real-time voice and multimodal model built on Gemini 3 Pro. Available to developers via the Gemini Live API in Google AI Studio and Vertex AI—and powering Gemini Live, Search Live, and Gemini Enterprise—it processes continuous audio, video, image, and text streams over bidirectional WebSocket sessions (open two-way connections supporting mid-sentence interruptions) across more than 90 languages, with a 128K-token input limit and 64K-token output limit. Rather than chaining separate speech recognition, text, and speech synthesis steps, it produces spoken responses directly with SynthID watermarking (an imperceptible marker identifying AI-generated audio). Google reported 90.8% on ComplexFuncBench Audio for multi-step tool calling and 36.1% on Scale AI's Audio MultiChallenge with thinking enabled.

## Why it matters
Combining native audio understanding, interruption handling, and multi-step tool execution in a single stream reduced latency for interactive voice agents.
