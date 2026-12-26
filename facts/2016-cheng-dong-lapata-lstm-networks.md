---
title: "Cheng, Dong, and Lapata introduce intra-attention in LSTM-Networks"
date: 2016-01-25
date_precision: day
lab: "University of Edinburgh"
kind: research
about_me: false
short: "University of Edinburgh researchers extend LSTMs with a memory tape and intra-attention, an early form of self-attention within sequence encoders."
sources:
  - url: https://arxiv.org/abs/1601.06733
    title: "Long Short-Term Memory-Networks for Machine Reading (arXiv)"
    primary: true
  - url: https://aclanthology.org/D16-1053/
    title: "Long Short-Term Memory-Networks for Machine Reading (EMNLP 2016)"
    primary: true
---

## What happened
On January 25, 2016, Jianpeng Cheng, Li Dong, and Mirella Lapata at the University of Edinburgh posted "Long Short-Term Memory-Networks for Machine Reading" on arXiv (later published in EMNLP 2016, pages 551–561). Standard Long Short-Term Memory (LSTM) recurrent networks compress prior context into a single fixed-size memory cell. To avoid that bottleneck, the authors proposed the Long Short-Term Memory-Network (LSTMN), replacing the single cell with a memory tape storing past token states and using intra-attention—attention operating within one sequence—to weigh earlier words as each token is read. Evaluated on language modeling (Penn Treebank), sentiment analysis (Stanford Sentiment Treebank), and natural language inference (SNLI, up to 86.3% accuracy), the model outperformed standard LSTM baselines while inducing latent relations among words.

## Why it matters
Applying attention within a sequence encoder rather than only across encoder and decoder helped pioneer self-attention, a core building block of later Transformer models.
