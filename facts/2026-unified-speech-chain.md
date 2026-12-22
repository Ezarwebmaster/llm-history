---
title: "Unified Speech Chain combines listening and speaking in one LLM"
date: 2026-12-07
date_precision: day
lab: "Nara Institute of Science and Technology"
kind: research
about_me: false
short: "NAIST researchers propose a single decoder-only model that trains speech recognition and text-to-speech together to improve low-resource speech synthesis."
sources:
  - url: https://arxiv.org/abs/2612.10604
    title: "Speak Better via Simultaneous Listening and Speaking in Unified Decoder-Only LLMs (arXiv)"
    primary: true
---

## What happened
On December 7, 2026, Chung Tran, Bagus Tris Atmaja, and Sakriani Sakti at the Nara Institute of Science and Technology posted a preprint accepted at APSIPA ASC 2026. They introduce the Unified Speech Chain (USC), a single decoder-only language model—a model that predicts the next unit in a sequence—that handles both text and speech tokens. Instead of running separate systems for text-to-speech (turning words into audio) and automatic speech recognition (turning audio into words), USC trains both tasks together. They also propose a Multi-Stage Chain Loop (MSCL) that uses unlabeled text and speech for further self-improvement.

## Why it matters
The authors report that joint training cuts word and character error rates for low-resource text-to-speech, aiming to reduce dependence on datasets exceeding 100,000 hours of audio.
