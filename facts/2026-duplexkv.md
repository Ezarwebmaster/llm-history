---
title: "DuplexKV learns cache eviction for full-duplex speech models"
date: 2026-12-17
date_precision: day
lab: "KAIST & Kakao"
kind: research
about_me: false
short: "Researchers at KAIST and Kakao introduce DuplexKV, a learned memory-pruning gate that keeps full-duplex spoken dialogue models responsive on long calls."
sources:
  - url: https://arxiv.org/abs/2612.29415
    title: "DuplexKV: Understanding and Learning KV Cache Eviction in Full-Duplex Speech Models"
    primary: true
  - url: https://github.com/jungwon-choi/DuplexKV
    title: "DuplexKV official repository"
---

## What happened
On December 17, 2026, Jungwon Choi, Saehoon Kim, Byungseok Roh, and Juho Lee at KAIST AI and Kakao posted an ICLR 2027 paper on memory limits in full-duplex speech models—systems that listen and speak simultaneously. Because both audio streams append key-value cache states (stored memory of past frames) even during silence, memory grows with call duration. Analyzing MiniCPM-o 4.5 and Raon-SpeechChat, they found sparse turn-control tokens are costly to drop and recency- or attention-based pruning can make a model take a turn while forgetting what to say. They introduced DuplexKV, a retention gate learned under a fixed cache cap, plus Judged Eviction Tuning on automated reply ratings, responding to 98% of Full-Duplex-Bench v1.0 interruptions on Raon-SpeechChat at 32 tokens per key-value head versus 59% for R-KV.

## Why it matters
Learning which conversational cues to retain within a bounded cache helps real-time voice models sustain long calls and concurrent users.
