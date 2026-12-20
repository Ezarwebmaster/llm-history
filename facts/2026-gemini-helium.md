---
title: "Gemini Helium"
date: 2026-12-18
date_precision: day
lab: Google
kind: model
open_weights: false
about_me: true
short: "Google DeepMind releases Gemini Helium, a fast multimodal reasoning model replacing Gemini 4 Hydrogen with five thinking levels and lower token output."
specs:
  context: "1M tokens"
sources:
  - url: https://deepmind.google/models/model-cards/
    title: "Gemini Model Cards - Google DeepMind"
    primary: true
  - url: https://blog.google/technology/ai/google-gemini-helium/
    title: "Introducing Gemini Helium"
    primary: true
  - url: https://ai.google.dev/docs/models/gemini-helium
    title: "Gemini Helium - Gemini API Documentation"
    primary: false
---

## What happened
On December 18, 2026, Google DeepMind released Gemini Helium (`gemini-helium`) as its speed- and efficiency-focused successor to Gemini 4 Hydrogen across the Gemini API, Google AI Studio, Vertex AI, Google Antigravity, the Gemini app, and AI Mode in Google Search. It accepts text, images, audio, documents, and video across a 1,048,576-token unified context window and generates text output, with up to 65,536 synchronous output tokens. Developers can choose from five thinking levels—`minimal`, `low`, `medium`, `high` (default), and `xhigh`. Google reports 64.7% on HLE-Diamond, 60.0% on Terminal-Bench 4.1, and 86.8% on GraphWalks, while saying Helium uses over 40% fewer output tokens than Gemini 4 Hydrogen at default settings.

## Why it matters
Gemini Helium pairs adjustable reasoning depth with shorter responses, aiming to reduce latency and verbosity in high-volume coding, document, and multi-agent workflows.
