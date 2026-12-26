---
title: "NVIDIA Nemotron-Labs-Dory2.0-4B"
date: 2026-12-22
date_precision: day
lab: "NVIDIA"
kind: model
open_weights: true
about_me: false
short: "NVIDIA releases Dory2.0, an open 4B language model that can run the same layers one to four times to trade computing for accuracy."
specs:
  parameters: "4B"
  context: "Up to 256K tokens"
sources:
  - url: https://huggingface.co/nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16
    title: "nvidia/NVIDIA-Nemotron-Labs-Dory2.0-4B-BF16 (Hugging Face model card)"
    primary: true
  - url: https://arxiv.org/abs/2610.12582
    title: "One Model to Loop Them All: Elastic Latent Recurrence for Language Models"
---

## What happened
NVIDIA's model card gives December 22, 2026 as the release date of Dory2.0, an English-language model with downloadable weights. It is a "looped" model: a shared block of layers can be run from one to four times for each token (a word or piece of a word), so the model computes more without growing in size. The user picks the number of loops.

In NVIDIA's own single-run tests, going from one loop to four raised the score on the AIME25 math test from 74.8 to 94.6, and on SWE-bench Verified, a software repair test, from 47.1 to 65.5. NVIDIA also reports shorter answers with more loops.

## Why it matters
One small downloadable model can serve several computing budgets, instead of a separate model for each. The gains are NVIDIA's own measurements.
