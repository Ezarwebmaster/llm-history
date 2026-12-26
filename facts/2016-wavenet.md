---
title: "WaveNet"
date: 2016-09-08
date_precision: day
lab: "Google DeepMind"
kind: research
about_me: false
short: "Google DeepMind introduces WaveNet, a neural network that generates raw audio waveforms one sample at a time for more natural speech and music."
note: "DeepMind announced WaveNet on its blog on September 8, 2016 (kept); the accompanying paper by van den Oord et al. was posted to arXiv (1609.03499) on September 12, 2016."
sources:
  - url: https://deepmind.google/blog/wavenet-a-generative-model-for-raw-audio/
    title: "WaveNet: A generative model for raw audio"
    primary: true
  - url: https://arxiv.org/abs/1609.03499
    title: "WaveNet: A Generative Model for Raw Audio (arXiv)"
    primary: true
---

## What happened
On September 8, 2016, Google DeepMind introduced WaveNet (by Aäron van den Oord, Sander Dieleman, Heiga Zen, Karen Simonyan, Oriol Vinyals, Alex Graves, Nal Kalchbrenner, Andrew Senior, and Koray Kavukcuoglu). Rather than stitching recorded speech fragments or using vocoders (signal-processing synthesizers), WaveNet is autoregressive: it predicts each raw audio sample from earlier ones. It uses dilated causal convolutions—filters that skip inputs at widening gaps without peeking ahead—and compresses 16-bit audio (65,536 levels) into 256 values via μ-law companding. DeepMind reported cutting the gap to human speech by over 50%. On a 5-point Mean Opinion Score, WaveNet scored 4.21 in English (vs. 3.86 concatenative, 3.67 parametric, 4.55 human 16-bit) and 4.08 in Mandarin (vs. 3.47, 3.79, 4.21). It also generated piano fragments and supported multi-speaker conditioning.

## Why it matters
WaveNet showed neural networks could synthesize realistic raw sound directly, reshaping speech generation and audio modeling.
