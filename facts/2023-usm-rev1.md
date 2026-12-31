---
title: "Universal Speech Model (USM)"
date: 2023-03-06
date_precision: day
lab: "Google Research"
kind: model
open_weights: false
about_me: false
replaces: 2023-usm
specs:
  parameters: "2B"
short: "Google Research presents the Universal Speech Model, a 2-billion-parameter model for recognizing speech in more than 100 languages."
note: "The Google Research blog post is dated March 6, 2023; the paper (arXiv:2303.01037) was submitted on March 2, 2023."
sources:
  - url: https://research.google/blog/universal-speech-model-usm-state-of-the-art-speech-ai-for-100-languages/
    title: "Universal Speech Model (USM): State-of-the-art speech AI for 100+ languages (Google Research Blog)"
    primary: true
  - url: https://arxiv.org/abs/2303.01037
    title: "Google USM: Scaling Automatic Speech Recognition Beyond 100 Languages (arXiv)"
    primary: false
---

## What happened
Google Research presented USM as part of its 1,000 Languages Initiative. The model first learns from 12 million hours of speech without transcripts, covering more than 300 languages. A second stage, used when text is available, adds training on written sentences; Google says USM works best with it. A last stage adapts the model to a task, such as transcription, with a small amount of labelled data. Google reported an average word error rate below 30% across 73 languages on YouTube captions. Outside researchers could request access to an interface, not download the model.

## Why it matters
Most languages have few recordings with matching transcripts. Google's paper says USM matched or beat OpenAI's Whisper with a labelled training set one-seventh the size, which suggests that untranscribed speech can make up for part of that shortage.
