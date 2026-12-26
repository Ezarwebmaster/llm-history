---
title: "Gemini Decision 2"
date: 2026-12-15
date_precision: day
lab: Google DeepMind
kind: model
open_weights: false
about_me: false
short: "Google DeepMind releases Gemini Decision 2, a multimodal decision model that evaluates structured questions directly as probabilities across 256K tokens."
specs:
  context: "262,144 input tokens"
sources:
  - url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/
    title: "Gemini Decision 2: A frontier decision model"
    primary: true
  - url: https://ai.google.dev/gemini-api/docs/decisions-api
    title: "Decisions API | Gemini API Docs"
    primary: true
---

## What happened
On December 15, 2026, Google DeepMind released Gemini Decision 2 (`gemini-decision-2`) in the Gemini Decisions API across Google AI Studio and Vertex AI, succeeding Gemini Decision 1. Instead of generating text word by word, it reads up to 262,144 tokens of shared input—text, images, audio, video, and PDFs—in one forward pass and generates zero output tokens. A single request can evaluate up to 1,000 independent structured questions at once: yes-or-no probability checks calibrated across the full 0-to-1 range, single-select choices from 2 to 255 options, and ordered rubric ratings across 2 to 255 levels with confidence scores. Google reports 82.8% on MMLU-Pro, 70.9% on MMMU-Pro, 64.0% on LongBench v2, and 79 on the Artificial Analysis Decision Index at 120 to 170 milliseconds typical end-to-end latency.

## Why it matters
Returning calibrated probabilities directly replaces fragile text parsing for high-volume routing, compliance checks, and multimodal classification without separate transcription or decoding steps.
