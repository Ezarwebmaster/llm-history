---
title: "MusicLM"
date: 2023-01-26
date_precision: day
lab: "Google Research"
kind: model
open_weights: false
about_me: false
short: "Google Research introduces MusicLM, a hierarchical sequence-to-sequence model generating 24 kHz music from text prompts and melodies, alongside MusicCaps."
sources:
  - url: https://arxiv.org/abs/2301.11325
    title: "MusicLM: Generating Music From Text (arXiv)"
    primary: true
  - url: https://google-research.github.io/seanet/musiclm/examples/
    title: "MusicLM: Generating Music From Text — Audio Examples"
    primary: false
  - url: https://blog.google/technology/ai/musiclm-google-ai-test-kitchen/
    title: "Turn ideas into music with MusicLM (Google Blog)"
    primary: false
---

## What happened
On January 26, 2023, Andrea Agostinelli, Timo I. Denk, Zalán Borsos, and ten Google Research colleagues introduced MusicLM, a text-to-music model trained on 280,000 hours of audio. Extending AudioLM's hierarchical token prediction, it aligns text and audio via MuLan (a joint music-text embedding model), predicts semantic tokens from w2v-BERT (a self-supervised audio encoder), and reconstructs 24 kHz waveforms with SoundStream (a neural audio codec). MusicLM generates minutes-long tracks from captions and reshapes hummed or whistled melodies into prompted styles. The authors released MusicCaps, a benchmark of 5,521 musician-annotated music-text pairs, while withholding model weights after finding approximate training-data memorization in roughly 1% of tested clips; Google opened a public preview in AI Test Kitchen on May 10, 2023.

## Why it matters
MusicLM showed hierarchical discrete-token models could generate coherent, text-conditioned music over several minutes, paving the way for Google's Lyria music models.
