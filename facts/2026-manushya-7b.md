---
title: "Manushya-7B"
date: 2026-12-24
date_precision: day
lab: "IIT Gandhinagar"
kind: model
open_weights: true
about_me: false
specs:
  parameters: "7.7B"
short: "IIT Gandhinagar releases Manushya-7B, an open 7.7B full-duplex Hindi speech-to-speech model trained mostly on speaker-separated web audio."
sources:
  - url: https://arxiv.org/abs/2612.40799
    title: "Manushya-7B: Full-Duplex Spoken Dialogue in Hindi (arXiv)"
    primary: true
  - url: https://huggingface.co/LingoIITGN/Manushya-7B
    title: "LingoIITGN/Manushya-7B on Hugging Face"
    primary: true
---

## What happened
On December 24, 2026, the Lingo Research Group at IIT Gandhinagar released Manushya-7B (arXiv:2612.40799), an open-weight 7.7-billion-parameter full-duplex Hindi speech-to-speech model under CC-BY-4.0. Full-duplex systems listen and speak simultaneously to handle interruptions, pauses, and listener cues ("backchannels"), which previously demanded expensive studio-recorded two-channel conversations. Built on the Moshi Temporal-and-Depth Transformer architecture with a frozen Mimi audio codec and a 32,000-token Hindi vocabulary, Manushya-7B was pretrained on 16,503.4 hours of speaker-separated Creative Commons YouTube dialogue and fine-tuned on 150 hours of two-channel IndicVoices conversations in roughly 600 H200 GPU-hours. The authors reported users kept the floor in 95.0% of backchannel tests versus 55.0% for the Human-1 baseline, and released a 1,000-hour SAIL dataset subset.

## Why it matters
Mining speaker-separated web audio lowers the data barrier for building responsive, real-time voice models in languages beyond English.
