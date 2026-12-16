---
title: "Cartesia Sonic 3.6"
date: 2026-08-27
date_precision: day
lab: "Cartesia"
kind: model
open_weights: false
about_me: false
short: "Cartesia releases Sonic 3.6, a real-time State Space Model for streaming speech synthesis across 44 languages and over 60 locales."
sources:
  - url: https://cartesia.ai/blog/introducing-sonic-3-6
    title: "Introducing Sonic-3.6 (Cartesia Blog)"
    primary: true
  - url: https://docs.cartesia.ai/build-with-cartesia/tts-models/latest
    title: "Sonic TTS Models Documentation (Cartesia)"
    primary: false
---

## What happened
On August 27, 2026, Cartesia released Sonic 3.6 (`sonic-3.6`, snapshot `sonic-3.6-2026-08-27`), a hosted text-to-speech model on its streaming API. Built on a State Space Model—a sequence network that updates a compact hidden state step by step instead of attending over every past token—it targets live voice agents, with Cartesia reporting under-90-millisecond time to first audio. The release covers 44 languages across over 60 locales, adding Odia, Urdu, and Hinglish code-switching in Devanagari or Latin script, while inferring pacing and intonation from text without manual markup tags. Cartesia says listeners preferred Sonic 3.6 over Sonic 3.5 in up to 93% of blind tests across 15 locales.

## Why it matters
Delivering sub-100-millisecond multilingual speech synthesis with State Space Models shows non-Transformer architectures serving real-time conversational voice agents.
