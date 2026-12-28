---
title: "Alice AI Foundation LLM"
date: 2026-09-21
date_precision: day
lab: Yandex
kind: model
open_weights: true
about_me: false
short: "Yandex releases the weights of Alice AI Foundation LLM, an 80-billion-parameter base model trained from scratch, under the Apache 2.0 licence."
specs:
  parameters: "80B total, 3B active"
  context: "262,144 tokens"
sources:
  - url: https://www.yandex.ru/company/news/21-09-2026-03
    title: "Яндекс выложил в опенсорс свою новую ИИ-модель, обученную с нуля (Yandex, in Russian)"
    primary: true
  - url: https://huggingface.co/yandex/AliceAI-Foundation-80B-A3B-Base
    title: "AliceAI-Foundation-80B-A3B-Base model card (Hugging Face)"
note: "The date is that of Yandex's announcement. The Hugging Face repository was created earlier, on September 12, 2026."
---

## What happened
On September 21, 2026, Yandex announced the open release of Alice AI Foundation LLM, which it says was trained entirely from scratch. It is a base model: it has learned from text but has not yet been tuned to act as an assistant. It is divided into specialised parts, so only 3 billion of its 80 billion parameters work at a time, which lowers the cost of running it.

Yandex also published two tests of factual knowledge in Russian, WikiWebFacts and HardMultiQA, saying English-language tests could not judge that knowledge objectively.

## Why it matters
Developers can study the model or build on it, including commercially. Yandex says it beats some larger open models on Russian facts, a claim that rests on its own measurements. It calls the model experimental, a trial of design choices for a future reasoning model behind its Alice AI assistant.
