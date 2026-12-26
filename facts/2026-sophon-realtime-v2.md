---
title: "Sophon-Realtime v2"
date: 2026-12-08
date_precision: day
lab: "Adventists AI"
kind: model
open_weights: true
about_me: false
specs:
  parameters: "29B"
short: "Adventists AI releases Sophon-Realtime v2, an Apache 2.0 29B full-duplex voice model separating instant spoken replies from background reasoning."
sources:
  - url: https://arxiv.org/abs/2612.12517
    title: "Speak Early, Commit Late: An Anchor-Producer Architecture for Thinking While Speaking in a Full-Duplex Voice Model (arXiv)"
    primary: true
  - url: https://huggingface.co/adventists-ai/Sophon-Realtime-v2-29B
    title: "adventists-ai/Sophon-Realtime-v2-29B (Hugging Face)"
    primary: true
  - url: https://github.com/adventists-ai/sophon-realtime
    title: "adventists-ai/sophon-realtime (GitHub)"
    primary: false
---

## What happened
On December 8, 2026, researchers at Adventists AI, Zhejiang University, the University of Virginia, and the University of Sydney posted "Speak Early, Commit Late" (`arXiv:2612.12517`) alongside Apache 2.0 weights for Sophon-Realtime v2 (`29B` parameters). Built around a 27B reasoning backbone paired with a speech synthesizer, the full-duplex voice model handles simultaneous listening, barge-in interruptions, and spoken responses without an intermediate text-transcription step. To let a voice assistant speak immediately while still taking seconds to reason, the authors run one model across three concurrent roles: a turn judge, an executive producer that reasons silently in the background, and an anchor that speaks clause by clause under a commitment policy barring final answers until the producer finishes verifying them. On Big Bench Audio, the authors report 97.1% accuracy.

## Why it matters
Decoupling conversational pacing from background deliberation offers open-weight voice models a practical way to keep sub-second response latency without sacrificing multi-step reasoning.
