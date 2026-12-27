---
title: "SpeechReader lets text LLMs process speech via SpectroText"
date: 2026-12-23
date_precision: day
lab: "UT Austin & Meta FAIR"
kind: research
about_me: false
short: "UT Austin and Meta FAIR introduce SpeechReader, turning speech into plain-text SpectroText so frozen text LLMs can understand, edit, and generate audio."
sources:
  - url: https://arxiv.org/abs/2612.39974
    title: "SpeechReader: Text LLMs Understand, Edit, and Generate Speech without Ever Hearing It (arXiv)"
    primary: true
---

## What happened
On December 23, 2026, researchers from the University of Texas at Austin and Meta FAIR posted *SpeechReader* on arXiv. Rather than training a multimodal audio model on paired speech and text, their system converts a speech spectrogram—a visual map of sound frequencies over time—into SpectroText, a human-readable plain-text sequence of speech sounds annotated with duration, pitch, loudness, and spectral shape. A frozen text-only language model reads or edits that text, and a separate decoder reconstructs audio from it. The authors report up to 83.7% accuracy on speech questions in MMAU test-mini and lower voice-cloning word error rate on Seed-TTS-eval from 28.6% to 5.4%.

## Why it matters
Encoding speech as readable text lets standard text models perform speech understanding and multi-turn editing without audio fine-tuning that can weaken text abilities.
