---
title: "Deepgram Flux STT v1.5"
date: 2026-12-17
date_precision: day
lab: "Deepgram"
kind: model
open_weights: false
about_me: false
short: "Deepgram releases Flux STT v1.5, adding cross-turn context, word-level language tags, and 55-language support for conversational voice agents."
sources:
  - url: https://developers.deepgram.com/changelog/2026/12/17
    title: "Deepgram Changelog: December 17, 2026"
    primary: true
  - url: https://developers.deepgram.com/docs/flux-model-versions
    title: "Flux Model Versions (Deepgram Docs)"
    primary: false
---

## What happened
On December 17, 2026, Deepgram released Flux STT v1.5, updating its hosted conversational speech-to-text models for real-time voice agents (`flux-general-en-v1.5` for English and `flux-general-multi-v1.5` for multilingual streams). Unlike v1.0, v1.5 adds cross-turn context, drawing on earlier parts of an ongoing conversation when transcribing each new turn. Deepgram reports that this improves accuracy across full utterances and short replies such as confirmations, names, and account numbers, while making prompted keyterms more effective. The multilingual variant expands coverage from 10 to 55 languages and adds per-word `language` tags inside `TurnInfo` messages to track mid-turn language switches. Deepgram also introduced explicit versioned model identifiers and `model_info` connection metadata while keeping unversioned aliases on v1.0 temporarily.

## Why it matters
Feeding prior conversational turns directly into streaming speech recognition lowers errors on brief replies and strengthens multilingual voice-agent pipelines.
