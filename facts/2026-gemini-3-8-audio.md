---
title: "Gemini 3.8 Audio"
date: 2026-09-15
date_precision: day
lab: Google DeepMind
kind: model
open_weights: false
about_me: false
short: "Google DeepMind introduces the Gemini 3.8 Audio family, pairing low-latency live voice models with expressive text-to-speech variants."
specs:
  context: "128K input (Live) / 8K input (TTS)"
sources:
  - url: https://deepmind.google/models/model-cards/gemini-3-8-audio/
    title: "Gemini 3.8 Audio - Model Card"
    primary: true
  - url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-3-8-live-gemini-3-8-live-extended-thinking/
    title: "Introducing Gemini 3.8 Live and Gemini 3.8 Live Extended Thinking"
    primary: false
note: "The Gemini 3.8 Audio model card (September 15, 2026) covers Live, Live Extended Thinking, Flash TTS, and Flash-Lite TTS; the TTS endpoints rolled out to developers on September 22–23, 2026."
---

## What happened
On September 15, 2026, Google DeepMind introduced the Gemini 3.8 Audio model family, built on Gemini 3 Pro. Its conversational tier comprises Gemini 3.8 Live and Gemini 3.8 Live Extended Thinking, native speech-to-speech models taking audio, images, video, and text up to 128K tokens (64K audio/text output, or optional 24 FPS Live Avatar video). Both support automatic switching across 97 languages and background tool calls during conversation; Extended Thinking adds deeper background reasoning and reached 82.6 on Artificial Analysis' Speech-to-Speech Quality Index. Its speech-synthesis tier—Gemini 3.8 Flash TTS (130 languages) and Flash-Lite TTS (101 languages)—accepts up to 8K text tokens to generate 24 kHz audio with inline vocal tags, voice design from prompts, and multi-speaker dialogue.

## Why it matters
Unifying real-time audio reasoning and controllable multi-speaker speech synthesis under one model family moved voice agents beyond rigid turn-taking speech pipelines.
