---
title: "AudioPaLM"
date: 2023-06-22
date_precision: day
lab: "Google"
kind: model
open_weights: false
about_me: false
short: "Google introduces AudioPaLM, fusing PaLM-2 and AudioLM into one multimodal language model for speech recognition and speech-to-speech translation."
sources:
  - url: https://arxiv.org/abs/2306.12925
    title: "AudioPaLM: A Large Language Model That Can Speak and Listen (arXiv)"
    primary: true
  - url: https://google-research.github.io/seanet/audiopalm/examples/
    title: "AudioPaLM: A Large Language Model That Can Speak and Listen — Examples"
    primary: false
---

## What happened
On June 22, 2023, Paul K. Rubenstein and 29 Google colleagues posted AudioPaLM, a decoder-only Transformer merging text modeling from PaLM-2 with audio generation from AudioLM in one shared vocabulary of text and discrete speech tokens (produced by w2v-BERT and Google's Universal Speech Model, USM). Initializing an 8-billion-parameter AudioPaLM-2 model from pretrained text-only PaLM-2 weights transferred linguistic knowledge to speech recognition, text-to-speech, and speech-to-speech translation while preserving speaker identity and intonation—even transferring a voice across languages from a short spoken prompt. On the CoVoST 2 speech-to-text translation benchmark, AudioPaLM-2 8B reached 37.8 BLEU, and pairing it with SoundStorm (a parallel neural audio generator) further improved CVSS speech-to-speech translation scores. Google did not release model weights.

## Why it matters
AudioPaLM showed that initializing a unified speech-and-text Transformer from a text LLM enables zero-shot cross-lingual speech translation and cross-lingual voice transfer.
