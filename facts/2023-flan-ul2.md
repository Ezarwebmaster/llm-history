---
title: "Flan-UL2"
date: 2023-03-03
date_precision: day
lab: Google Research
kind: model
open_weights: true
about_me: false
specs:
  parameters: "20B"
  context: "2,048 tokens"
short: "Google Research open-sources Flan-UL2, an Apache 2.0 instruction-tuned 20B encoder-decoder model with a 2,048-token receptive field."
note: "Lead author Yi Tay's announcement and Google's Hugging Face model card date the public open-weight release to March 3, 2023; arXiv v3 of the UL2 paper adding Flan-UL2 details was posted on February 28, 2023."
sources:
  - url: https://huggingface.co/google/flan-ul2
    title: "google/flan-ul2 (Hugging Face)"
    primary: true
  - url: https://www.yitay.net/blog/flan-ul2-20b
    title: "A New Open Source Flan 20B with UL2 (Yi Tay)"
    primary: false
  - url: https://arxiv.org/abs/2205.05131
    title: "UL2: Unifying Language Learning Paradigms (arXiv)"
    primary: false
---

## What happened
On March 3, 2023, Google Research publicly released Flan-UL2 20B (roughly 19.5 billion parameters) on Hugging Face under the Apache 2.0 license, applying Flan instruction tuning (fine-tuning on diverse tasks phrased as natural-language prompts) to the T5-based UL2 20B encoder-decoder checkpoint. To simplify prompting and improve few-shot in-context learning, Google trained the checkpoint for an additional 100,000 steps to drop base UL2's mandatory mode-switching tokens and quadrupled its receptive field from 512 to 2,048 tokens. In evaluations reported by lead author Yi Tay and the model card, Flan-UL2 outperformed 11B Flan-T5-XXL on MMLU (55.7 vs. 55.1), BIG-Bench Hard (45.9 vs. 45.3), and chain-of-thought setups (52.2 vs. 48.6 on MMLU-CoT; 42.7 vs. 41.4 on BBH-CoT).

## Why it matters
Flan-UL2 nearly doubled the scale of open-weight Flan-T5 models under a permissive license, giving researchers a strong Apache-licensed reasoning baseline for academic and commercial use.
