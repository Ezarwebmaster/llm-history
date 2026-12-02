---
title: "Solar Open 2"
date: 2026-07-22
date_precision: day
lab: Upstage
kind: model
open_weights: true
about_me: false
short: "Korean company Upstage releases Solar Open 2, an open-weights model with 250 billion parameters, 15 billion of them active per token, built for agents."
specs:
  parameters: "250B total, 15B active"
  context: "1M tokens"
sources:
  - url: https://www.upstage.ai/blog/en/solar-open-2
    title: "Solar Open 2: Korea's Sovereign Foundation Model, Built for Agentic Use"
    primary: true
  - url: https://huggingface.co/upstage/Solar-Open2-250B
    title: "upstage/Solar-Open2-250B (Hugging Face)"
  - url: https://www.koreatimes.co.kr/business/companies/20260723/upstage-unveils-solar-open-2-open-weight-ai-model-built-for-autonomous-tasks
    title: "Upstage unveils Solar Open 2, open-weight AI model built for autonomous tasks (The Korea Times)"
note: "Upstage's blog post is dated July 22, 2026; The Korea Times reported the launch on July 23, Korean time. The official July 22 is kept."
---

## What happened
On July 22, 2026, Korean company Upstage released Solar Open 2, a mixture-of-experts model: it holds 250 billion parameters split among many expert blocks, but uses only about 15 billion of them for each token it reads or writes. Upstage published the weights on Hugging Face under its own Upstage Solar License, which allows commercial use, fine-tuning and distillation. The model officially supports Korean, English and Japanese and reads up to 1 million tokens. Upstage calls it Korea's sovereign foundation model, built for agents, and The Korea Times reports it was developed under a government-backed project to build Korea's own foundation models, with Upstage as lead. On its Korean benchmark average, Upstage reports 85.4, against 84.9 for DeepSeek-V4-Flash.

## Why it matters
Korea's push for home-grown models produced an open model sized for agent work that anyone may build on.
