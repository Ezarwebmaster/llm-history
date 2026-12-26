---
title: "AudioLM"
date: 2022-09-07
date_precision: day
lab: "Google Research"
kind: research
about_me: false
short: "Google Research introduces AudioLM, a framework that models speech and piano audio directly as discrete token sequences without text transcripts."
sources:
  - url: https://arxiv.org/abs/2209.03143
    title: "AudioLM: a Language Modeling Approach to Audio Generation (arXiv)"
    primary: true
  - url: https://google-research.github.io/seanet/audiolm/examples/
    title: "AudioLM: Audio Examples — Google Research"
    primary: false
---

## What happened
On September 7, 2022, Zalán Borsos and ten colleagues at Google Research posted AudioLM, treating raw audio generation as a language modeling task over discrete tokens rather than text. To combine long-range coherence with high sound fidelity, AudioLM pairs two token types: semantic tokens obtained by clustering intermediate activations of w2v-BERT (a self-supervised speech representation model) via k-means into 1,024 clusters, and acoustic tokens from SoundStream (a neural audio codec) operating on 16 kHz audio at 6,000 bits per second. A hierarchical model first predicts semantic tokens, then coarse and fine SoundStream quantizer layers. Given a three-second LibriSpeech prompt without transcripts, AudioLM continued speech with matching speaker identity and prosody; human raters achieved a 51.2% success rate distinguishing real speech from continuations, near random chance.

## Why it matters
AudioLM showed that autoregressive token prediction could sustain coherent speech and piano music from raw audio alone, laying groundwork for later audio language models.
