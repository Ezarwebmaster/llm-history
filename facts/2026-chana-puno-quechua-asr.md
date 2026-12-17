---
title: "Chana team reports top Puno Quechua speech recognition result"
date: 2026-12-15
date_precision: day
lab: Chana team (PUCP)
kind: research
about_me: false
short: "A Peruvian team describes speech recognition systems for Puno Quechua that took first, second and fourth place in a shared task at SIMBig 2026."
sources:
  - url: https://arxiv.org/abs/2612.25566
    title: "Yachachiq-Yachakuq: Teacher-Student Transfer and Candidate Reranking for Puno Quechua ASR"
    primary: true
---

## What happened
On December 15, 2026, Arturo Oncevay and seven colleagues posted the systems their team, Chana (PUCP), entered in a shared task on recognizing spoken Puno Quechua. A large 7-billion-parameter "teacher" model labeled extra audio and passed what it knew to a much smaller "student" model, which could run on cheaper graphics cards. Several candidate transcripts were then compared, and a second model picked the most likely one using Quechua text and Puno dialect cues. On the official test, their largest system got 11.93% of words wrong and placed first; the organisers' strongest baseline got 18.81%.

## Why it matters
Quechua is spoken by millions of people but has little recorded and transcribed speech. The work shows how a large model can help train small ones that run on modest hardware for such languages.
