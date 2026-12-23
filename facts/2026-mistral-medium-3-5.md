---
title: "Mistral Medium 3.5"
date: 2026-04-29
date_precision: day
lab: "Mistral AI"
kind: model
open_weights: true
about_me: false
short: "Mistral Medium 3.5, a 128-billion-parameter dense model, unifies reasoning, multimodal and coding work in one set of weights."
specs:
  parameters: "128B"
  context: "256k tokens"
sources:
  - url: https://huggingface.co/mistralai/Mistral-Medium-3.5-128B
    title: "Mistral Medium 3.5 128B model card (Hugging Face)"
    primary: true
  - url: https://rits.shanghai.nyu.edu/ai/mistral-medium-3-5-launches-with-vibe-remote-coding-agents/
    title: "Mistral Medium 3.5 Launches with Vibe Remote Coding Agents (NYU Shanghai RITS)"
    primary: false
note: "The Hugging Face card gives no launch date, and its repository timestamp (2026-03-31) differs. The April 29 date comes from the NYU report; I could not open a Mistral announcement page."
---

## What happened
According to NYU Shanghai's RITS report, Mistral AI launched Mistral Medium 3.5 on April 29, 2026, with its Vibe remote coding agents. The model is dense, with 128 billion parameters and a 256k context window. It accepts text and image input and produces text. Mistral calls it its first flagship "merged" model: one set of weights handles instruction-following, reasoning and coding, and reasoning effort is set per request. Mistral reports 77.6% on SWE-Bench Verified and 91.4% on τ³-Telecom. The weights are on Hugging Face under a modified MIT license, and the model replaces Devstral 2 in the Vibe CLI.

## Why it matters
Mistral merges several earlier model lines into one, so developers choose a reasoning level instead of picking a separate reasoning, multimodal or coding model. The benchmark figures are Mistral's own.
