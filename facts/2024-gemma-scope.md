---
title: "Gemma Scope"
date: 2024-07-31
date_precision: day
lab: Google DeepMind
kind: research
about_me: false
short: "Google DeepMind releases Gemma Scope, over 400 open sparse autoencoders built to inspect internal features across Gemma 2 models."
sources:
  - url: https://deepmind.google/blog/gemma-scope-helping-the-safety-community-shed-light-on-the-inner-workings-of-language-models/
    title: "Gemma Scope: helping the safety community shed light on the inner workings of language models"
    primary: true
  - url: https://arxiv.org/abs/2408.05147
    title: "Gemma Scope: Open Sparse Autoencoders Everywhere All At Once on Gemma 2"
    primary: true
  - url: https://huggingface.co/google/gemma-scope
    title: "google/gemma-scope on Hugging Face"
    primary: false
note: "Announced July 31, 2024 alongside Gemma 2 2B and ShieldGemma; the technical report (arXiv:2408.05147) was submitted August 9, 2024."
---

## What happened
On July 31, 2024, Google DeepMind released Gemma Scope alongside Gemma 2 2B and ShieldGemma. It provides more than 400 open sparse autoencoders (auxiliary networks that break dense hidden activations into sparser, easier-to-read patterns) using the JumpReLU activation function (a thresholded rule that zeroes out small values to isolate distinct signals). Released under a CC BY 4.0 license on Hugging Face with interactive demos on Neuronpedia, the suite covers every layer and sublayer of Gemma 2 2B and 9B base models, plus select layers of Gemma 2 27B and comparison checkpoints on instruction-tuned 9B. Google reported over 30 million learned features in total, trained on budgets ranging from 4B to 16B tokens depending on width.

## Why it matters
Training sparse autoencoders across full model layers is expensive, so open-sourcing them lowered the barrier for safety and interpretability researchers studying concepts inside language models.
