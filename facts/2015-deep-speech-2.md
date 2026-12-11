---
title: "Deep Speech 2"
date: 2015-12-08
date_precision: day
lab: "Baidu Research"
kind: research
about_me: false
short: "Baidu Research posts Deep Speech 2, training one end-to-end recurrent neural architecture to recognize both English and Mandarin speech at scale."
sources:
  - url: https://arxiv.org/abs/1512.02595
    title: "Deep Speech 2: End-to-End Speech Recognition in English and Mandarin (arXiv:1512.02595)"
    primary: true
  - url: https://proceedings.mlr.press/v48/amodei16.html
    title: "Deep Speech 2: End-to-End Speech Recognition in English and Mandarin (ICML 2016, PMLR v48)"
    primary: false
note: "The arXiv preprint (1512.02595v1) was submitted on December 8, 2015; the paper was later presented at ICML 2016 (PMLR Volume 48, June 2016), so the original December 8, 2015 date is kept."
---

## What happened
On December 8, 2015, Dario Amodei, Rishita Anubhai, Eric Battenberg, Andrew Ng, and collaborators at Baidu Research posted `arXiv:1512.02595`, introducing Deep Speech 2. Instead of hand-built phonetic dictionaries and multi-stage pipelines per language, one deep recurrent neural network—a sequence model updating hidden memory step by step—mapped audio spectrograms (time-frequency sound plots) directly to text. It stabilized deep networks via batch normalization (rescaling layer outputs) and aligned audio with characters via Connectionist Temporal Classification (a loss function requiring no frame-by-frame timing labels). Custom multi-GPU communication gave a 7x training speedup across 11,940 hours of English and 9,400 hours of Mandarin speech, reaching a 5.33% word error rate on LibriSpeech `test-clean` versus 5.83% for crowdsourced human transcribers.

## Why it matters
Deep Speech 2 showed that scaling data, compute, and one end-to-end neural architecture could replace language-specific speech pipelines.
