---
title: "Mistral 5 Flash"
date: 2026-12-17
date_precision: day
lab: Mistral AI
kind: model
open_weights: true
about_me: false
short: "Mistral AI releases a public preview of Mistral 5 Flash, a 422B-parameter open-weight model for coding and multi-step tasks."
specs:
  parameters: "422.1B total (24.1B active)"
  context: "1M tokens"
sources:
  - url: https://huggingface.co/mistralai/NemoChonk-Flash-422B-A24B-Preview
    title: "NemoChonk-Flash-422B-A24B-Preview on Hugging Face"
    primary: true
  - url: https://docs.mistral.ai/models/mistral-5-flash
    title: "Mistral 5 Flash model documentation"
    primary: true
  - url: https://docs.mistral.ai/resources/release-notes/2026-12-17-mistral-5-nano-and-flash-public-preview
    title: "Mistral 5 Nano and Mistral 5 Flash in Public Preview"
---

## What happened
On December 17, 2026, Mistral AI released Mistral 5 Flash as a public preview, on its API and as downloadable weights, together with the smaller Mistral 5 Nano. Mistral says it trained the model jointly with NVIDIA, then refined it itself for coding and for agents, programs that carry out a task in several steps. The model is a mixture of experts: it has 422 billion parameters, the adjustable numbers learned in training, but uses only about 24 billion for each piece of text.

## Why it matters
Anyone can download the weights, but the license has limits: companies above a set annual revenue, and businesses selling access to the model as a service, need a separate agreement with Mistral.
