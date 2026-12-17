---
title: "Google researchers post the Tacotron speech synthesis paper"
date: 2017-03-29
date_precision: day
lab: Google
kind: research
about_me: false
short: "Tacotron learns to turn written characters into speech from examples of text paired with recordings."
sources:
  - url: https://arxiv.org/abs/1703.10135v1
    title: "Tacotron: A Fully End-to-End Text-To-Speech Synthesis Model"
    primary: true
---

## What happened
Yuxuan Wang and colleagues posted a paper on Tacotron, a system trained on text paired with recordings. Given written characters, it predicts a representation of how the speech sounds in short slices of time, then converts that representation into an audio waveform. The authors reported that listeners rated its US English speech more natural than that of the production system they tested against.

## Why it matters
The experiment showed that a neural network could learn much of the path from spelling to speech directly from paired examples. Generating short slices also let it predict the sound faster than methods that generated one audio sample at a time, according to the authors.
