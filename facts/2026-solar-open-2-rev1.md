---
title: "Solar Open 2"
date: 2026-07-22
date_precision: day
lab: Upstage
kind: model
open_weights: true
replaces: 2026-solar-open-2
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
On July 22, 2026, Korean company Upstage released Solar Open 2, a mixture-of-experts model holding 250 billion parameters split across specialized sub-networks, with about 15 billion active per token. Upstage published the weights on Hugging Face under its Apache 2.0-based Upstage Solar License, which permits commercial use, fine-tuning and distillation on condition that derivative models begin their name with "Solar", display a "Built with Solar" notice, and include a copy of the license. It supports Korean, English and Japanese with a 1-million-token context window. Upstage calls it Korea's sovereign foundation model for agents, and reports an 85.4 Korean benchmark average versus 84.9 for DeepSeek-V4-Flash.

## Why it matters
Korea's government-backed push for domestic models produced an open-weights agent model developers can adapt under clear branding terms.
