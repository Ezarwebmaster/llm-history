---
title: "DeepSeek V4.1 Flash 1214"
date: 2026-12-14
date_precision: day
lab: DeepSeek
kind: model
open_weights: true
about_me: false
short: "DeepSeek releases V4.1-Flash-1214 under the MIT license, adding parallel tool calling and desktop computer-use support over a 1M-token context window."
specs:
  context: "1M tokens"
sources:
  - url: https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash-1214
    title: "deepseek-ai/DeepSeek-V4.1-Flash-1214 on Hugging Face"
    primary: true
  - url: https://api-docs.deepseek.com/updates/
    title: "DeepSeek API Change Log"
    primary: false
---

## What happened
On December 14, 2026, DeepSeek released DeepSeek-V4.1-Flash-1214 across its web client, app, API (`deepseek-flash`), and Hugging Face under the MIT license. Built as a multimodal Mixture-of-Experts model—routing each token through specialized sub-networks—using a Causal Encoder-Decoder design and Compressed Sparse Attention 2 with FP4 quantization to shrink its key-value cache across a 1-million-token context window, it was jointly trained on NVIDIA GPUs and Huawei Ascend 950DT accelerators. DeepSeek says the checkpoint adds parallel tool calling to cut multi-turn round-trip wait times and supports long-horizon desktop computer use via compatible agent harnesses, reporting 61.1 on Terminal-Bench 4.1 (up from 39.2 on V4.1-Flash-1017), 46.5 on Terminal-Bench Science 0.1, 83.3 on the OSWorld V2.1 offline subset, and 65.7 on THU-ResearchMath.

## Why it matters
Shipping fast open-weight parallel tool execution and GUI control on dual NVIDIA–Ascend training infrastructure brings lightweight agentic automation to local deployments.
