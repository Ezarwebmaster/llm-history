---
title: "Nemotron 3.5 Decision 8B"
date: 2026-12-15
date_precision: day
lab: "NVIDIA"
kind: model
open_weights: true
about_me: false
specs:
  parameters: "8.49B"
short: "NVIDIA releases Nemotron 3.5 Decision, an open 8B model that picks among options for AI agents by returning probabilities instead of text."
note: "NVIDIA's model card gives December 15, 2026 on Hugging Face and the NVIDIA API Catalog; some outlets say December 16, so the card's date is kept."
sources:
  - url: https://build.nvidia.com/nvidia/nemotron-3.5-decision-8b/modelcard
    title: "NVIDIA Nemotron 3.5 Decision 8B model card"
    primary: true
---

## What happened
On December 15, 2026, NVIDIA released Nemotron 3.5 Decision 8B, an open-weight model of about 8.5 billion parameters, on Hugging Face and its API Catalog, under the OpenMDW License Agreement 1.1. Instead of writing prose, it reads supplied evidence and a list of options, then returns a probability for each option, for steps such as routing a request to a larger model or reviewing a proposed action. Its model card gives a score of 66 on Artificial Analysis's Decision Index v2.1, for one quantized build served on DeepInfra.

## Why it matters
Agent builders can hand the frequent, bounded choices to a small, fast model and send only the hard cases to a larger one. This kind of split is becoming a design pattern for agent systems.
