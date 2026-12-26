---
title: "Gemini Live Duplex 1"
date: 2026-12-16
date_precision: day
lab: Google DeepMind
kind: model
open_weights: false
about_me: false
short: "Google DeepMind releases Gemini Live Duplex 1, a full-duplex audio-visual model that listens, sees, and speaks simultaneously on a shared timeline."
specs:
  context: "64K tokens"
sources:
  - url: https://deepmind.google/models/model-cards/gemini-live-duplex-1/
    title: "Gemini Live Duplex 1 - Model Card"
    primary: true
  - url: https://blog.google/technology/ai/pushing-the-frontier-of-natural-conversations-with-gemini-live-1-and-gemini-live-duplex-1/
    title: "Pushing the frontier of natural conversations with Gemini Live 1 and Gemini Live Duplex 1"
    primary: false
  - url: https://ai.google.dev/gemini-api/docs/live
    title: "Live API | Gemini API Docs"
    primary: false
---

## What happened
On December 16, 2026, Google DeepMind launched Gemini Live Duplex 1 (`gemini-live-duplex-1`) alongside Gemini Live 1, exposing it in Google AI Studio and the Live Interactions API (`v1beta`) over WebRTC or WebSockets. Built primarily on Gemini 3 Pro with extended capabilities from Gemini 4 Hydrogen, it supports full-duplex interaction—listening, viewing live video, and speaking simultaneously rather than waiting for turn-taking pauses. It processes continuous 200-millisecond audio frames and 1-frame-per-second camera or screen video while generating 24 kHz spoken audio within a 64K-token context window, using parallel background reasoning for tool calls and Google Search. The model handles mid-sentence interruptions ("barge-ins"), listener acknowledgments ("backchannels"), and proactive interjections. Google DeepMind reports an 88.4% four-task average on Full-Duplex-Bench v1.5 and introduced LiveAV-Bench to evaluate real-time audio-visual dialogue.

## Why it matters
Full-duplex streaming replaces rigid walkie-talkie pauses in voice agents with continuous listening and live visual grounding.
