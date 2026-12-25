---
title: "Gemini Live 1"
date: 2026-12-16
date_precision: day
lab: Google DeepMind
kind: model
about_me: false
short: "Google DeepMind releases Gemini Live 1, a real-time voice and video model supporting 70+ languages and 2,000+ voices for production agents."
specs:
  context: "128K tokens"
sources:
  - url: https://deepmind.google/models/model-cards/gemini-live-1/
    title: "Gemini Live 1 - Model Card"
    primary: true
  - url: https://blog.google/technology/ai/pushing-the-frontier-of-natural-conversations-with-gemini-live-1-and-gemini-live-duplex-1/
    title: "Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1"
    primary: false
  - url: https://ai.google.dev/gemini-api/docs/live
    title: "Live API | Gemini API Docs"
    primary: false
---

## What happened
On December 16, 2026, Google DeepMind launched Gemini Live 1 (`gemini-live-1`) alongside its full-duplex sibling, Gemini Live Duplex 1. According to its model card, Gemini Live 1 is built primarily on Gemini 3 Pro with extended capabilities from Gemini 4 Hydrogen, accepting audio, images, video, and text up to a 128K-token context window and outputting audio and text up to 64K tokens. Google positions it for production voice agents across more than 70 languages and over 2,000 preset voices. Developers can access it in Google AI Studio and the Gemini API over WebRTC (a browser-friendly real-time connection) or WebSockets, with configurable background reasoning levels (`minimal`, `low`, `medium`, or `high`) for multi-step tool calls.

## Why it matters
Gemini Live 1 turns real-time multimodal voice dialogue into a multilingual production engine, separating scalable turn-based voice agents from experimental full-duplex conversation models.
