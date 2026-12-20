---
title: "Mistral 5 Nano"
date: 2026-12-17
date_precision: day
lab: Mistral AI
kind: model
open_weights: true
about_me: false
short: "Mistral AI releases Mistral 5 Nano, a 95.2B-parameter open-weight multimodal model with 6.7B active parameters and a 1M-token context window."
specs:
  parameters: "95.2B total (6.7B active)"
  context: "1M tokens"
sources:
  - url: https://huggingface.co/mistralai/NemoChonk-Nano-95B-A7B-Preview
    title: "mistralai/NemoChonk-Nano-95B-A7B-Preview on Hugging Face"
    primary: true
  - url: https://mistral.ai/news/mistral-5/
    title: "Mistral 5 announcement (Mistral AI)"
    primary: false
---

## What happened
On December 17, 2026, Mistral AI released a preview of Mistral 5 Nano (published on Hugging Face as `NemoChonk-Nano-95B-A7B-Preview`, alongside Mistral 5 Flash), jointly pretrained with NVIDIA through the Nemotron Coalition. It uses a Mixture-of-Experts architecture—routing each token through only a subset of specialized sub-networks—activating 6.7 billion of its 95.2 billion total parameters per token. The model handles text and image inputs across a 1-million-token context window, supports adjustable reasoning effort and tool calling, and runs on a single NVIDIA H100 or H200 GPU. Its weights use the Mistral 5 Ecosystem Open-Weight License (a modified MIT license requiring separate agreements for large enterprises or model-hosting services), and Mistral says it surpasses Mistral Large 4 on coding, science, and agent benchmarks.

## Why it matters
Fitting a million-token multimodal reasoning model onto one enterprise GPU lowers the hardware barrier for organizations self-hosting open-weight agents.
