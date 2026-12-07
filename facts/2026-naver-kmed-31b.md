---
title: "NAVER KMed-31B"
date: 2026-11-21
date_precision: day
lab: NAVER
kind: research
about_me: false
short: "NAVER details KMed-31B, a 31-billion-parameter medical language model built by merging four task-specific specialist models into Gemma-4-31B-IT."
specs:
  parameters: "31B"
sources:
  - url: https://arxiv.org/abs/2611.28719
    title: "KMed-31B Technical Report (arXiv:2611.28719)"
    primary: true
  - url: https://huggingface.co/papers/2611.28719
    title: "KMed-31B Technical Report on Hugging Face Papers"
    primary: false
---

## What happened
On November 21, 2026, NAVER's KMed Team posted the KMed-31B technical report (`arXiv:2611.28719`), detailing a 31-billion-parameter medical language model post-trained from Google's open-weight Gemma-4-31B-IT for local hospital hardware. To avoid performance trade-offs between reference-checked medical exams and open-ended clinical questions, the authors split training into four task categories, trained separate specialist models with tailored feedback, and merged them through Multi-teacher On-policy Delta Distillation—having specialist teachers guide one student model on its own outputs—alongside a synthetic primary-care dialogue corpus. The authors report raising HealthBench Hard scores from 23.80 to 51.48 in thinking mode while maintaining medical multiple-choice accuracy.

## Why it matters
Training separate task specialists before merging them shows how compact models built for private on-premises hardware can improve complex clinical dialogue without losing factual medical recall.
