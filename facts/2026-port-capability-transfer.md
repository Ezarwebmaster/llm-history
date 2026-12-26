---
title: "PORT transfers capabilities across model families without retraining"
date: 2026-12-20
date_precision: day
lab: "Fudan, Tianjin, KAUST & BEDI Cloud"
kind: research
about_me: false
short: "Researchers introduce PORT, portable plug-in modules that add biomedical or safety capabilities to frozen language models from different families."
sources:
  - url: https://arxiv.org/abs/2612.32946
    title: "PORT: Plug-In Capability Transfer Across Model Families (arXiv)"
    primary: true
---

## What happened
On December 20, 2026, Wei Zhai, Xiang Liu, Ziwei Li, and colleagues from Fudan University, Tianjin University, KAUST, and BEDI Cloud submitted "PORT: Plug-In Capability Transfer Across Model Families" to arXiv. Instead of fine-tuning target models or building custom pair bridges, PORT packages a skill as a standalone plug-in module. A parameter-free step maps the module's output into a frozen target's native token space, even across different vocabularies. On 12 frozen models from four families, two biomedical PORT modules cut perplexity—a measure of prediction uncertainty—on all 24 pairs, averaging a 56.65% drop across 18 vocabulary-mismatched pairs and beating LoRA and domain-adaptive pretraining on 14 of them. A single safety module cut mean attack success on WildJailbreak from 15.20% to 2.83% across two foreign families.

## Why it matters
PORT suggests specialized skills and guardrails can be trained once and reused across unrelated model families without retraining hosts.
