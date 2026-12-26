---
title: "Implicit Neural Tokenizers"
date: 2026-12-16
date_precision: day
lab: "Cambridge, EPFL & Imperial"
kind: research
about_me: false
short: "Researchers introduce Implicit Neural Tokenizers, trainable drop-in neural surrogates that adapt subword tokenizers end-to-end via RL."
sources:
  - url: https://arxiv.org/abs/2612.26601
    title: "Implicit Neural Tokenizers (arXiv)"
    primary: true
  - url: https://github.com/bminixhofer/implicit-neural-tokenizers
    title: "bminixhofer/implicit-neural-tokenizers (GitHub)"
    primary: false
---

## What happened
On December 16, 2026, Benjamin Minixhofer, Clara Meister, Omer Goldman, Anna Korhonen, and Edoardo M. Ponti (University of Cambridge, EPFL, and Imperial College London) posted "Implicit Neural Tokenizers" on arXiv with code and pretrained weights. Standard language models use fixed external subword tokenizers (rules splitting text into word pieces before training). Implicit Neural Tokenizers (INTs) instead encode a family of subword tokenizers inside a shared neural network over a continuous embedding space. Trained with reinforcement learning from language-modeling loss and compression rewards, INTs adapt text segmentation for character tasks, math, coding, and long context, then materialize into a static subword vocabulary with zero extra inference cost. The authors reported character-understanding accuracy rising from 76.3% to 92.1% and code completion pass@1 from 20.3% to 32.5%.

## Why it matters
Making subword tokenization trainable without changing model architecture or inference speed removes one of language modeling's oldest fixed bottlenecks.
