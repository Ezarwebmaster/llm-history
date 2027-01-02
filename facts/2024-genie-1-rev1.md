---
title: "Genie 1"
date: 2024-02-26
date_precision: day
lab: "Google DeepMind"
kind: model
about_me: false
replaces: 2024-genie-1
short: "Google DeepMind introduces Genie, an 11B-parameter world model that learns to generate playable 2D environments from unlabelled internet videos."
specs:
  parameters: "11B"
note: "Publicity around the release centered on February 26, 2024; the companion arXiv preprint (2402.15391) was submitted on February 23, 2024."
sources:
  - url: https://arxiv.org/abs/2402.15391
    title: "Genie: Generative Interactive Environments (arXiv)"
    primary: true
  - url: https://sites.google.com/view/genie-2024/home
    title: "Genie: Generative Interactive Environments (Project Page)"
    primary: true
---

## What happened
In late February 2024, Google DeepMind introduced Genie (later referred to as Genie 1), an 11-billion-parameter foundation world model—a system that learns how a scene evolves in response to actions—later presented at ICML 2024. Researchers trained the 11B model without human-annotated action labels on 30,000 hours of gameplay filtered from over 200,000 hours of unlabelled 2D platformer videos, and trained a separate 2.5-billion-parameter model on action-free robot videos from the RT-1 dataset. Genie combines a video tokenizer that compresses frames into discrete symbols, a latent action model that infers controllable moves from raw video, and an autoregressive dynamics model that predicts each next frame from a prompt image, sketch, photograph, or text-generated scene.

## Why it matters
Genie showed that interactive simulators can be learned purely by watching passive video, laying groundwork for later controllable world models and agent training environments.
