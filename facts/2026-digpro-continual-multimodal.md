---
title: "DiGPro reduces forgetting in continual multimodal tuning"
date: 2026-12-23
date_precision: day
lab: "Amap, Tübingen & UNSW/CSIRO"
kind: research
about_me: false
short: "Researchers propose DiGPro, a gradient-projection method that cuts catastrophic forgetting during sequential LoRA tuning of multimodal models."
note: "Hugging Face Papers lists December 23, 2026; one paper index displayed December 19, 2026."
sources:
  - url: https://arxiv.org/abs/2612.32044
    title: "Concentrated Gradients Amplify Forgetting: Dominant-direction Projection for Continual Multimodal Learning (arXiv)"
    primary: true
  - url: https://huggingface.co/papers/2612.32044
    title: "DiGPro (Hugging Face Papers)"
    primary: false
  - url: https://github.com/AMAP-ML/DiGPro
    title: "AMAP-ML/DiGPro (GitHub)"
    primary: false
---

## What happened
In December 2026, researchers from Amap (Alibaba), the University of Tübingen, and UNSW / Data61 (CSIRO) published "Concentrated Gradients Amplify Forgetting: Dominant-direction Projection for Continual Multimodal Learning" (arXiv:2612.32044). Studying sequential LoRA (low-rank adaptation, an efficient fine-tuning technique) instruction tuning on Multimodal Large Language Models, the authors found that catastrophic forgetting—losing earlier skills when learning new tasks—intensifies when parameter updates concentrate narrowly along shared high-sensitivity directions. They introduced DiGPro (Dominant-direction Gradient Projection), which tracks recent gradient directions in a rolling buffer, extracts their dominant subspace via adaptive rank selection, and dampens parallel update components during optimization without requiring replay data or stored prior-task subspaces. Across five visual question answering tasks in the MLLM-DCL benchmark, the paper reports average forgetting falling from 14.06% with standard LoRA to 2.27% with DiGPro.

## Why it matters
DiGPro offers a replay-free way to keep updating multimodal language models on new tasks without wiping out what they already learned.
