---
title: "JetBrains Mellum2.1"
date: 2026-10-08
date_precision: day
lab: JetBrains
kind: model
open_weights: true
about_me: false
short: "JetBrains releases Mellum2.1, an open 12B mixture-of-experts model retrained with reinforcement learning to work as a coding agent."
specs:
  parameters: "12B total, 2.5B active"
sources:
  - url: https://blog.jetbrains.com/ai/2026/10/mellum2-1-gets-to-work-a-fast-open-model-for-coding-agents/
    title: "Mellum2.1 Gets to Work: A Fast Open Model for Coding Agents"
    primary: true
---

## What happened
On October 8, 2026, JetBrains, the maker of programming tools, released Mellum2.1 on Hugging Face under the Apache 2.0 license. It keeps the design of Mellum2, open-sourced in June: a mixture-of-experts model, which sends each word through only part of its network, with 12 billion parameters of which 2.5 billion are active at a time. Almost all the new work went into reinforcement learning, training by trial and reward, run in millions of sandboxed coding environments, so the model can explore a codebase, edit files and check its own changes.

## Why it matters
JetBrains pitches it as a small model that developers can run on their own hardware for coding sub-agents, keeping code private. The company says it serves almost twice as many tokens as Qwen3.5-9B under heavy load.
