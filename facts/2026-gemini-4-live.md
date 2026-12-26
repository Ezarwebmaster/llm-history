---
title: "Gemini 4 Live"
date: 2026-12-02
date_precision: day
lab: Google DeepMind
kind: model
open_weights: false
about_me: false
short: "Google DeepMind releases Gemini 4 Live, a real-time multimodal voice model cutting time-to-first-audio to 0.39 seconds with configurable thinking levels."
specs:
  context: "128K tokens"
sources:
  - url: https://deepmind.google/models/model-cards/gemini-4-audio/
    title: "Gemini 4 Audio - Model Card"
    primary: true
  - url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-live-gemini-4-live-translate/
    title: "Introducing Gemini 4 Live and Gemini 4 Live Translate"
    primary: false
  - url: https://ai.google.dev/gemini-api/docs/live
    title: "Live API | Gemini API Docs"
    primary: false
---

## What happened
On December 2, 2026, Google DeepMind released Gemini 4 Live (`gemini-4-live`) in Google AI Studio and the Gemini Live API alongside its speech-translation sibling, Gemini 4 Live Translate. Accepting audio, images, video, and text across a 128K-token (131,072-token) input window and generating up to 64K tokens of audio and text, it merges fast turn-taking and deeper deliberation into one endpoint. Google reports a 0.39-second time-to-first-audio—more than three times faster than Gemini 3.8 Live—while optional `minimal`, `low`, `medium`, and `high` background thinking levels support multi-step tool calls during speech, reaching 79.6% on Tau Voice v2 at high thinking. It adds over 2,000 preset voices, custom voice replication, 8 kHz telephony speech detection, and proactive video responses when a camera or screen feed changes.

## Why it matters
Combining sub-400-millisecond voice latency with background reasoning lets one live model handle both fluid dialogue and multi-step tool execution.
