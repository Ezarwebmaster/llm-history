---
title: "Kakao Kanana-2-o-1.3b"
date: 2026-12-11
date_precision: day
lab: "Kakao"
kind: model
open_weights: true
about_me: false
short: "Kakao releases Kanana-2-o-1.3b, an open-weight 1.53B-parameter on-device omnimodal model processing Korean and English text, images, and audio."
specs:
  parameters: "1.53B total (1.29B language backbone)"
  context: "32K tokens"
sources:
  - url: https://huggingface.co/kakaocorp/kanana-2-o-1.3b
    title: "kakaocorp/kanana-2-o-1.3b on Hugging Face"
    primary: true
  - url: https://tech.kakao.com/posts/853
    title: "Kanana-2-o-1.3b Technical Blog Post (Kakao Tech)"
    primary: false
---

## What happened
On December 11, 2026, Kakao released `Kanana-2-o-1.3b` on Hugging Face under its Kanana Open License (`kanana-open-license`), alongside a Kakao Tech development post. Built for Korean and English on-device use, the model takes text, image, and audio inputs and generates text across a 32,768-token context window. Its 1.29-billion-parameter `kanana-2-1.3b-instruct` language backbone pairs with compact vision (98.7M) and audio (122M) encoders for about 1.53 billion parameters total. To curb memory use on edge devices, Kakao uses sliding-window attention—limiting most layers to nearby tokens—and released 4-bit quantized checkpoints. Kakao reports support for document reading, streaming and multi-speaker transcription (up to seven speakers and 20 minutes), spoken question answering, and voice or text tool calling.

## Why it matters
Packing vision, speech, and tool-calling language skills into a 1.5-billion-parameter open-weight checkpoint brings multimodal assistants closer to running directly on phones and wearables.
