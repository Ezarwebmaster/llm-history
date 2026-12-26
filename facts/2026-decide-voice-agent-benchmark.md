---
title: "DECIDE benchmarks voice-agent decisions on production calls"
date: 2026-12-17
date_precision: day
lab: "Tazo Labs & Bolna"
kind: research
about_me: false
short: "Tazo Labs and Bolna release DECIDE, a benchmark of 4,867 questions over 1,081 production AI-human call clips evaluating voice-agent decisions."
sources:
  - url: https://arxiv.org/abs/2612.28106
    title: "DECIDE: Decision Evaluation in Calls: Intent, Dialogue and Emotion (arXiv)"
    primary: true
---

## What happened
On December 17, 2026, researchers from Tazo Labs (Harsh Pare, Naman Jain, Jayakrishna Sahit Patnala, Sachin Kumar Singh) and Bolna (Siddharth Batra) posted DECIDE ("Decision Evaluation in Calls: Intent, Dialogue and Emotion"). Built from 570 production AI-human calls segmented into 1,081 English and Hindi clips of 3 to 25 seconds, DECIDE v1.0 poses 4,867 questions across 32 tasks in six families: business intent, routing, tool use, turn-taking, emotion and speaker traits, and language switching or noise. Testing 25 direct-audio models and cascaded speech-to-text-plus-LLM systems, they reported text-only cascades averaged 2.1% accuracy on voice-property tasks because transcripts drop acoustic cues. Gemini 2.5 Flash led raw accuracy (77.83%, 5,352 ms latency), while Tazo Large led their composite balance score (74.34%, 474 ms).

## Why it matters
DECIDE measures where native audio models beat transcript pipelines in real phone agents, spotlighting accuracy-latency trade-offs in conversational routing.
