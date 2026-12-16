---
title: "MolmoWeb 2"
date: 2026-12-02
date_precision: day
lab: Allen Institute for AI (Ai2)
kind: model
open_weights: true
about_me: false
short: "Ai2 releases MolmoWeb 2, open web agents that read screenshots of a page and choose where to click, type or scroll."
sources:
  - url: https://allenai.org/blog/MolmoWeb2
    title: "Introducing MolmoWeb 2: Advancing open visual web agents with reinforcement learning"
    primary: true
  - url: https://huggingface.co/allenai/molmoweb2_27B
    title: "allenai/molmoweb2_27B (Hugging Face model card)"
---

## What happened
On December 2, 2026, the Allen Institute for AI (Ai2) released MolmoWeb 2, a family of web agents built on Alibaba's Qwen3.5 models, from a 4-billion-parameter model up to 27 billion; a 2-billion-parameter version followed on December 16. The agent looks at a screenshot of the current page and outputs the next browser action. Ai2 trained it with reinforcement learning, a method where the model improves by trial and reward, and released the weights, its training data of about 34,000 browsing sessions, and its training and evaluation code. Ai2 reports 94.2% on the WebVoyager test for the 27B model, just behind GLM-5.3-Flash at 95.4%.

## Why it matters
Most capable web agents are closed. Ai2 publishes the full recipe, though it notes that scores on live websites change over time and depend on how success is judged.
