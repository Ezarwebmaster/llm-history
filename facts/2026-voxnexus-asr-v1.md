---
title: "VoxNexus-ASR-v1 and the Open VN streaming speech benchmark"
date: 2026-12-09
date_precision: day
lab: "VoxNexus"
kind: research
about_me: false
short: "VoxNexus releases sub-30M open-weight streaming speech models and Open VN, a 1,246-hour Mandarin-English benchmark across diverse real-world audio."
sources:
  - url: https://arxiv.org/abs/2612.14803
    title: "VoxNexus-ASR-v1: Compact On-Device Streaming Speech Recognition (arXiv)"
    primary: true
  - url: https://huggingface.co/collections/voxnexusai/voxnexus-asr
    title: "VoxNexus-ASR Collection — Hugging Face"
    primary: false
---

## What happened
On December 9, 2026 (revised December 16), Mingjie Chen, Hengyao Bao, Xiao Li, Dong Yu, and colleagues at VoxNexus published `VoxNexus-ASR-v1` (`arXiv:2612.14803`) alongside open-weight models on Hugging Face under the VoxNexus ASR Community License 1.0. The release pairs `VoxNexus-ASR-en-24M-v1` (24M parameters) and `VoxNexus-ASR-zh-28M-v1` (28M parameters)—compact Zipformer transducers, a streaming speech architecture processing audio in incremental chunks—that support both causal streaming and full-context offline decoding from one weight set. They also open-sourced Open VN, a 47-component, roughly 1,246-hour Mandarin and English benchmark evaluating 115 systems across noisy, accented, and far-field speech. The authors report 8.38% offline and 9.41% streaming word error rate on the nine-set Open ASR Leaderboard for the English model, running faster than real time on six phones down to a 2 GB device.

## Why it matters
Competitive streaming accuracy below 30 million parameters shows everyday smartphones can transcribe challenging real-world speech offline without cloud APIs.
