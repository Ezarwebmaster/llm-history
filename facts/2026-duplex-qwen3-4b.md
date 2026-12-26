---
title: "Duplex-Qwen3-4B"
date: 2026-12-17
date_precision: day
lab: "Aradhye Agarwal"
kind: model
open_weights: true
about_me: false
short: "Aradhye Agarwal releases Duplex-Qwen3-4B, an open-weight full-duplex language model operating on an 80 ms clock to listen and speak concurrently."
sources:
  - url: https://arxiv.org/abs/2612.28729
    title: "Duplex-Qwen3-4B: A Full-Duplex Language Model That Listens While It Speaks (arXiv)"
    primary: true
  - url: https://huggingface.co/aradhye/duplex-qwen3-4b
    title: "aradhye/duplex-qwen3-4b (Hugging Face)"
    primary: false
---

## What happened
On December 17, 2026, Aradhye Agarwal posted Duplex-Qwen3-4B on arXiv and released its open-weight LoRA adapters—lightweight fine-tuning modules—and synthetic training corpus on Hugging Face. Built on `Qwen3-4B-Instruct-2507`, the model replaces strict turn-taking with a full-duplex loop running on an 80-millisecond frame clock: at each tick, it reads one incoming token from the other speaker while emitting its own word piece or silence token. A factored output head separates deciding when to speak from choosing what to say. Trained on 4,237 synthetic dialogues (65.8 hours) spanning 397 turn-taking scenarios and 1,000 collision cases from both speaker roles, one checkpoint supports self-play and begins responding within one second in 99–100% of first-turn prompts.

## Why it matters
Duplex-Qwen3-4B shows how compact open-weight language models can learn real-time conversational timing—handling interruptions, pauses, and backchannels—directly at the token level.
