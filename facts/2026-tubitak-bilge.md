---
title: "TÜBİTAK BİLGEM Bilge"
date: 2026-12-11
date_precision: day
lab: "TÜBİTAK BİLGEM"
kind: model
open_weights: true
about_me: false
short: "TÜBİTAK BİLGEM releases the first open-weight Bilge Turkish language models, led by Bilge-9B-base trained from scratch."
sources:
  - url: https://bilge.gov.tr/
    title: "BİLGE - TÜBİTAK BİLGEM"
    primary: true
  - url: https://huggingface.co/BILGEM-AI
    title: "BILGEM-AI on Hugging Face"
    primary: false
  - url: https://huggingface.co/BILGEM-AI/Bilge-9B-base
    title: "BILGEM-AI/Bilge-9B-base on Hugging Face"
    primary: false
---

## What happened
On December 11, 2026, Turkey's state research center TÜBİTAK BİLGEM released the first open-weight models in its Turkish-first Bilge family under the Bilge Community License (`bilge-community-1.0`, incorporating Apache 2.0 terms) via `bilge.gov.tr` and Hugging Face (`BILGEM-AI`). The initial rollout includes `Bilge-9B-base`, a 9-billion-parameter base transformer trained from scratch with a 40,960-token context window and a custom Turkish-optimized tokenizer, alongside `Bilge-embedding-1B` for semantic search and `Bilge-gemma3-27b-translate` for Turkish-English translation. According to TÜBİTAK BİLGEM, the training corpus filtered roughly 1 trillion Turkish words down to 250 billion tokens across Turkish, English, math, and code.

## Why it matters
Distributing locally runnable open weights rather than a hosted chatbot lets Turkish institutions adapt models on their own hardware while keeping data on premises.
