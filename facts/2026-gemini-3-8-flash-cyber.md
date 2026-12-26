---
title: "Gemini 3.8 Flash Cyber"
date: 2026-09-02
date_precision: day
lab: Google
kind: model
open_weights: false
about_me: false
short: "Google introduces Gemini 3.8 Flash Cyber, a cybersecurity-specialized model gated through the Fairwind Program for vulnerability detection and code patching."
specs:
  context: "1M input, 64K output"
sources:
  - url: https://storage.googleapis.com/deepmind-media/gemini/gemini_3_8_flash_cyber_evals.pdf
    title: "Gemini 3.8 Flash Cyber - Model evaluation"
    primary: true
  - url: https://cloud.google.com/vertex-ai/generative-ai/docs/model-reference/gemini-3-8-flash-cyber
    title: "Gemini 3.8 Flash Cyber — Google Cloud Documentation"
    primary: true
  - url: https://blog.google/innovation-and-ai/models-and-research/gemini-models/3-8-flash-and-3-8-flash-cyber/
    title: "Introducing Gemini 3.8 Flash and 3.8 Flash Cyber"
    primary: false
---

## What happened
On September 2, 2026, Google and Google DeepMind introduced Gemini 3.8 Flash Cyber alongside Gemini 3.8 Flash as a cybersecurity-tuned variant (`gemini-3.8-flash-cyber`) of the 3.8 Flash architecture. It supports a 1,048,576-token context window and up to 65,536 output tokens, and is designed to pair with automated vulnerability-remediation agents such as CodeMender. Rather than releasing it on public APIs, Google restricts access to vetted defenders—including public authorities, critical infrastructure operators, and software maintainers—through its Fairwind Program. Google reported strong results on vulnerability reproduction and automated code-patching evaluations, including CyberGym (86.2%) and CWE-Bench (47.2% pass@1, the share of flaws fixed on the first attempt).

## Why it matters
Pairing a fast, long-context model with allowlisted access let Google deploy specialized vulnerability-finding and patching capabilities to defenders while limiting dual-use abuse.
