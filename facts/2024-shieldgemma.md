---
title: "ShieldGemma"
date: 2024-07-31
date_precision: day
lab: Google
kind: model
open_weights: true
about_me: false
specs:
  parameters: "2B, 9B, and 27B"
short: "Google releases ShieldGemma, a suite of open-weight Gemma 2 safety classifiers in 2B, 9B, and 27B sizes for filtering LLM inputs and outputs."
note: "Announced July 31, 2024 alongside Gemma 2 2B and Gemma Scope; arXiv:2407.21772 was submitted July 31 and updated August 4, 2024 (the step instruction listed 2024-08-06)."
sources:
  - url: https://arxiv.org/abs/2407.21772
    title: "ShieldGemma: Generative AI Content Moderation Based on Gemma (arXiv)"
    primary: true
  - url: https://huggingface.co/google/shieldgemma-2b
    title: "google/shieldgemma-2b on Hugging Face"
    primary: true
  - url: https://ai.google.dev/gemma/docs/shieldgemma
    title: "ShieldGemma documentation (Google AI for Developers)"
    primary: true
  - url: https://developers.googleblog.com/en/smaller-safer-more-transparent-advancing-responsible-ai-with-gemma/
    title: "Smaller, Safer, More Transparent: Advancing Responsible AI with Gemma (Google Developers Blog)"
    primary: false
---

## What happened
On July 31, 2024, Google released ShieldGemma, a family of open-weight text safety classifiers built on Gemma 2 instruction-tuned models in 2B, 9B, and 27B parameter sizes alongside Gemma 2 2B and Gemma Scope. Accompanying technical paper arXiv:2407.21772 describes a pipeline that evaluates both user prompts and model responses against customizable policy definitions across four harm areas: sexually explicit content, dangerous content, harassment, and hate speech. Rather than relying on fixed classification heads, ShieldGemma runs in scoring mode and predicts probabilities for a Yes or No policy-violation token. Google reported gains of +10.8% in AU-PRC (a precision-recall accuracy metric) over Llama Guard and +4.3% over WildGuard on public safety benchmarks.

## Why it matters
Releasing open guardrail classifiers in multiple sizes gave developers an auditable, self-hostable alternative to proprietary moderation APIs across cloud and edge deployments.
