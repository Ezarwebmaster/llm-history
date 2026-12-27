---
title: "SpeechDecisionBench"
date: 2026-12-22
date_precision: day
lab: "Liu and collaborators"
kind: research
about_me: false
short: "Researchers introduce SpeechDecisionBench, a synthetic benchmark testing whether speech models can make structured decisions from audio."
sources:
  - url: https://arxiv.org/abs/2612.36113
    title: "SpeechDecisionBench: Evaluating Structured Decisions from Speech (arXiv)"
    primary: true
---

## What happened
On December 22, 2026, Zefang Liu, Rongqing Huang, Sanjay Raghavendra, Chenyang Zhu, Pengshan Cai, Xujun Peng, Sangwoo Cho, Sambit Sahu, and Shi-Xiong Zhang posted *SpeechDecisionBench* on arXiv (2612.36113). Instead of measuring transcription accuracy or emotion labels, the benchmark pairs spoken audio with a predefined question and evaluates whether a system outputs the right structured decision: a binary judgment, a selection among options, or an ordinal score. Each test item is generated synthetically from configurable decision, difficulty, and speech settings, and an iterative hardening loop produces a harder subset called SpeechDecisionBench-Challenge. A single evaluation interface scores both end-to-end audio-language models and transcribe-then-decide pipelines.

## Why it matters
The authors report that leading systems still have wide headroom on SpeechDecisionBench-Challenge, and that task difficulty depends more on tracking state or choosing among many options than on acoustic conditions alone.
