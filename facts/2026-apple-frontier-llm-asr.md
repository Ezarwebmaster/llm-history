---
title: "Apple researchers publish an open training recipe for LLM speech recognition"
date: 2026-12-10
date_precision: day
lab: "Apple"
kind: research
about_me: false
short: "Apple researchers publish a three-stage training recipe and ablation study for pairing an acoustic encoder with an LLM for speech recognition."
sources:
  - url: https://arxiv.org/abs/2612.15931
    title: "How to Train a Frontier LLM-based ASR Model (arXiv)"
    primary: true
---

## What happened
On December 10, 2026, Apple researchers Shiladitya Dutta, Zakaria Aldeneh, Shaoen Qin, Loren Lugosch, Zijin Gu, and Tatiana Likhomanenko posted "How to Train a Frontier LLM-based ASR Model" on arXiv. The paper lays out a three-stage pipeline for automatic speech recognition—turning audio into text—that connects an acoustic encoder to a pre-trained language model decoder. First, the encoder is pre-trained with connectionist temporal classification, which aligns audio frames to text without manual timestamps; second, an adapter and decoder are fine-tuned on paired speech and transcripts; third, the decoder is refined via Group Relative Policy Optimization, a reinforcement learning method that compares candidate transcripts.

## Why it matters
Many leading speech systems omit training ablations in their reports. The authors report that their reproducible sweeps reach competitive English word error rates in the 1-billion-parameter class.
