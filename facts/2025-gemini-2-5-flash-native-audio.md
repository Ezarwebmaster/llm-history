---
title: "Gemini 2.5 Flash Native Audio"
date: 2025-05-20
date_precision: day
lab: Google
kind: model
about_me: false
short: "Google introduces native audio dialog for Gemini 2.5 Flash in the Live API, later updating it on December 12, 2025 with stronger tool calling and Vertex AI GA."
specs:
  context: "131,072 input tokens"
note: "Previewed May 20, 2025 as gemini-2.5-flash-preview-native-audio-dialog; updated Dec 12, 2025 as gemini-2.5-flash-native-audio-preview-12-2025 on the Gemini API and made GA on Vertex AI as gemini-live-2.5-flash-native-audio."
sources:
  - url: https://developers.googleblog.com/gemini-api-io-updates/
    title: "Gemini API updates at Google I/O 2025"
    primary: true
  - url: https://blog.google/products/gemini/gemini-audio-model-updates/
    title: "Improved Gemini audio models for powerful voice interactions"
    primary: true
  - url: https://cloud.google.com/blog/products/ai-machine-learning/gemini-live-api-available-on-vertex-ai
    title: "Gemini Live API available on Vertex AI"
    primary: false
---

## What happened
At Google I/O on May 20, 2025, Google previewed native audio dialog for Gemini 2.5 Flash in the Live API—processing raw audio directly inside one model instead of chaining separate speech-to-text, text, and text-to-speech systems. The preview offered 30+ voices across 24+ languages, affective dialog (responding to emotional tone), and proactive audio (distinguishing direct speech from background noise). On December 12, 2025, Google released an updated Gemini 2.5 Flash Native Audio model (`gemini-2.5-flash-native-audio-preview-12-2025`) supporting 131,072 input tokens and 8,192 output tokens, alongside general availability of the Live API on Vertex AI. Google reported 71.5% on ComplexFuncBench Audio and 90% instruction adherence (up from 84%), and rolled the model into Gemini Live and Search Live.

## Why it matters
Native audio processing brought tone awareness and smoother interruptions to the Gemini 2.5 Live API, reducing the latency and loss of vocal nuance caused by older multi-step voice pipelines.
