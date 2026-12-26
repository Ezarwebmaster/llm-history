---
title: "Gemini Decision 1"
date: 2026-11-11
date_precision: day
lab: Google DeepMind
kind: model
open_weights: false
about_me: false
short: "Google DeepMind releases Gemini Decision 1, its first specialized model for structured classification and scoring via the Decisions API."
specs:
  context: "262,144 input tokens"
sources:
  - url: https://blog.google/technology/developers/gemini-decisions-api/
    title: "Gemini Decisions API: Fast, calibrated multimodal decisions"
    primary: true
  - url: https://ai.google.dev/gemini-api/docs/decisions-api
    title: "Decisions API | Gemini API Docs"
    primary: false
---

## What happened
On November 11, 2026, Google DeepMind introduced Gemini Decision 1 (`gemini-decision-1`) alongside the Gemini Decisions API in Google AI Studio (`v1beta`). Unlike generative language models that output text word by word, Gemini Decision 1 evaluates closed-set questions in a single forward pass—reading the input once while generating zero output tokens—and returns calibrated probabilities and confidence scores. One request accepts up to 262,144 tokens of shared text, images, audio, video, or PDFs and scores up to 1,000 independent questions across three formats: yes-or-no checks (`noul`), single-select classification across 2 to 255 options (`choice`), and ordered rubric ratings across 2 to 255 levels (`score`). Google reported 150 to 250 millisecond latencies for inputs up to 16K tokens before releasing Gemini Decision 2 in December 2026.

## Why it matters
Dedicated decision models replace slow text generation and fragile output parsing with calibrated probabilities for high-volume routing, policy checks, and grading.
