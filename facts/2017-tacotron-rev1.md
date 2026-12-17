---
title: "Google researchers post the Tacotron speech synthesis paper"
date: 2017-03-29
date_precision: day
lab: Google
kind: research
about_me: false
replaces: 2017-tacotron
short: "Tacotron learns to turn written characters into speech from examples of text paired with recordings."
sources:
  - url: https://arxiv.org/abs/1703.10135v1
    title: "Tacotron: A Fully End-to-End Text-To-Speech Synthesis Model"
    primary: true
  - url: https://arxiv.org/html/1703.10135v1
    title: "Tacotron paper (v1), HTML version, table 2"
---

## What happened
Yuxuan Wang and colleagues posted a paper on Tacotron, a system trained on about 24.6 hours of a professional speaker's North American English, text paired with recordings. Given written characters, it predicts a spectrogram, a picture of how the sound's frequencies change over short slices of time, and a standard algorithm turns that into audio. In the authors' listening test, it scored 3.82 out of 5 for naturalness, above a parametric production system (3.69) but below a concatenative one that stitches recorded speech together (4.09).

## Why it matters
The experiment showed that a neural network could learn much of the path from spelling to speech directly from paired examples. Generating slices of sound rather than single audio samples also made it substantially faster than methods that generated one sample at a time, according to the authors.
