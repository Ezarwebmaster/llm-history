---
title: "Gemini Robotics-ER 1.6"
date: 2026-04-14
date_precision: day
lab: Google DeepMind
kind: model
open_weights: false
about_me: false
short: "Google DeepMind releases Gemini Robotics-ER 1.6 with multi-view success detection, gauge reading, and stronger spatial safety compliance."
specs:
  context: "131,072 input, 65,536 output tokens"
note: "The Gemini API preview (gemini-robotics-er-1.6-preview) was shut down on August 31, 2026, superseded by Gemini Robotics ER 2. DeepMind's model card rounds the context window to 128K tokens while the API documentation lists 131,072 input and 65,536 output tokens."
sources:
  - url: https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-robotics-er-1-6/
    title: "Gemini Robotics ER 1.6: Enhanced Embodied Reasoning"
    primary: true
  - url: https://deepmind.google/models/model-cards/gemini-robotics-er-1-6/
    title: "Gemini Robotics-ER 1.6 - Model Card - Google DeepMind"
    primary: true
  - url: https://ai.google.dev/gemini-api/docs/robotics-er
    title: "Gemini Robotics-ER documentation"
    primary: false
---

## What happened
On April 14, 2026, Google DeepMind released Gemini Robotics-ER 1.6 (`gemini-robotics-er-1.6-preview`), a vision-language model built on Gemini 3.0 Flash for embodied reasoning—high-level spatial planning and monitoring for physical robots. Accepting text, images, video, and audio via the Gemini API and AI Studio, it plans multi-step actions, verifies completion across multiple cameras, and calls tools or motion controllers (vision-language-action models). Developed with Boston Dynamics for Spot inspections, Google reports 93% accuracy reading analog gauges and sight glasses with agentic vision (86% without, versus 23% for ER 1.5), 80% on pointing and counting (up from 61%), and 90% single-view and 84% multi-view success detection. On safety benchmarks, box accuracy rose from 42.9% to 73.9% and point accuracy from 31.7% to 71.8%.

## Why it matters
Pairing multi-camera reasoning with gauge reading and safety checks pushed vision-language planners toward practical industrial inspection before Gemini Robotics ER 2 arrived in July 2026.
