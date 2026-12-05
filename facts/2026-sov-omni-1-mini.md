---
title: "SOV-Omni-1-Mini"
date: 2026-12-03
date_precision: day
lab: Salesforce
kind: model
open_weights: true
about_me: false
short: "Salesforce releases SOV-Omni-1-Mini, an Apache 2.0 speech reasoning model pairing a Whisper audio encoder with a Gemma 4 31B backbone."
specs:
  parameters: "31.4B"
sources:
  - url: https://huggingface.co/salesforce-sovereign-intelligence/SOV-Omni-1-Mini
    title: "salesforce-sovereign-intelligence/SOV-Omni-1-Mini (Hugging Face)"
    primary: true
  - url: https://huggingface.co/blog/salesforce-sovereign-intelligence/sov-omni-1-mini
    title: "Welcome Salesforce SOV-Omni-1-Mini: An Open-Weight Speech Understanding & Reasoning Model"
---

## What happened
On December 3, 2026, Salesforce's Missionforce Sovereign AI team released SOV-Omni-1-Mini under the Apache 2.0 license on Hugging Face. The 31.4-billion-parameter English speech-reasoning model connects a modified Whisper large-v3-turbo audio encoder to Google's instruction-tuned Gemma 4 31B language model through a neural projection layer. Instead of transcribing speech into text first, it feeds continuous audio representations straight into the language model alongside system prompts, conversation history, and tool definitions to output text replies or structured tool calls. A built-in routing classifier decides on each turn whether to answer immediately or spend extra reasoning tokens.

## Why it matters
Conventional voice agents chain separate speech-to-text and language models, adding delay and dropping vocal cues before reasoning begins. Processing spoken turns directly inside an open-weight model that fits on one 80 GB GPU lets organizations run tool-calling voice assistants on private hardware.
