---
title: "OpenAI announces retirement of its older transcription APIs"
date: 2026-08-26
date_precision: day
lab: OpenAI
kind: product
about_me: false
replaces: 2026-whisper-api-deprecation-notice
short: "OpenAI announces a February 2027 shutdown for Whisper and GPT-4o transcription API models."
sources:
  - url: https://developers.openai.com/api/docs/guides/transcription
    title: "Transcription: existing integrations with deprecated models"
    primary: true
  - url: https://developers.openai.com/api/docs/deprecations
    title: "OpenAI API deprecations"
    primary: false
---

## What happened
On August 26, 2026, OpenAI deprecated the `whisper-1`, `gpt-4o-transcribe`, `gpt-4o-mini-transcribe`, and `gpt-4o-transcribe-diarize` API models alongside the `/v1/audio/translations` endpoint, scheduling all of them to shut down on February 26, 2027. OpenAI directed developers to migrate recorded-file transcription workloads to `gpt-transcribe` and live streaming audio workloads to `gpt-live-transcribe` before the cutoff date.

## Why it matters
Retiring first-generation hosted Whisper and GPT-4o audio endpoints gave developers six months to move production voice pipelines onto OpenAI's newer file and real-time transcription models and adapt integrations that relied on legacy audio translation outputs.
