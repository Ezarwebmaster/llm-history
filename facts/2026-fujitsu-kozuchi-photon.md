---
title: "Fujitsu Kozuchi PHOTON"
date: 2026-12-04
date_precision: day
lab: "Fujitsu"
kind: research
about_me: false
short: "Fujitsu unveils Kozuchi PHOTON, a hierarchical architecture converting open-weight Transformers for faster long-context inference, plus a 35B LLM."
sources:
  - url: https://global.fujitsu/en-global/pr/news/2026/12/04-02
    title: "Fujitsu accelerates transformer-based LLMs up to 10x with new AI architecture and model conversion technology"
    primary: true
---

## What happened
On December 4, 2026, Fujitsu announced Fujitsu Kozuchi PHOTON (Parallel Hierarchical Operation for Top-down Networks) and began customer proof-of-concept trials alongside its Multi LLM Orchestrator. Standard Transformer models compare tokens pairwise across a prompt, making long inputs memory-heavy. PHOTON instead processes text hierarchically in meaningful chunks, inspecting fine detail top-down only when needed, and converts existing open-weight Transformers without full retraining. On roughly 1-million-token workloads, Fujitsu reported around 10x higher inference throughput—11.4x on Laguna S 2.1 (118B) and 9.3x on Inkling 2 Small (594B). Fujitsu also trained a 35-billion-parameter sovereign model from scratch, Fujitsu Kozuchi PHOTON 35B A3B, reporting a 56.5% geometric mean (multiplicative average) across 26 benchmarks versus 37.6% for Gemma 4 26B A4B.

## Why it matters
Converting existing open-weight Transformers into a hierarchical layout offers a way to cut long-context serving overhead without retraining frontier weights from scratch.
