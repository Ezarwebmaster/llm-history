---
title: "Post-Refusal Suspicion Circuit in Language Models"
date: 2026-12-04
date_precision: day
lab: "Hanyang University"
kind: research
about_me: false
short: "Hanyang University researchers trace post-jailbreak over-refusal across eight open-weight language models to a compact internal suspicion circuit."
sources:
  - url: https://arxiv.org/abs/2612.07331
    title: "Suspicion of the user outlasts a refused jailbreak through a neural circuit in language models (arXiv:2612.07331)"
    primary: true
  - url: https://huggingface.co/papers/2612.07331
    title: "Suspicion of the user outlasts a refused jailbreak on Hugging Face Papers"
    primary: false
---

## What happened
On December 4, 2026, Keuntae Kim and Yong Suk Choi of Hanyang University submitted `arXiv:2612.07331`, investigating why language models refuse harmless requests after blocking an earlier attack. Across eight open-weight models, they traced this carry-over to a compact neural circuit carrying an internal "suspicion" of the user, inferred from past actions while leaving the new prompt's representation unchanged. A few attention heads (parts of the network that read earlier conversation turns) activate late-layer neurons that push subsequent answers toward refusal. In Llama models, that same internal direction also defends against jailbreaks (attempts to bypass safety rules) that split a harmful goal into harmless-looking steps.

## Why it matters
Pinpointing this shared signal lets developers reduce false refusals—by clearing only that internal signal or adding output checks—without sacrificing protection against multi-step attacks.
