---
title: "PaLM-E"
date: 2023-03-06
date_precision: day
lab: "Google"
kind: model
open_weights: false
about_me: false
specs:
  parameters: "12B, 84B, 562B"
short: "Google and TU Berlin introduce PaLM-E, an embodied multimodal language model feeding images and robot sensor data directly into PaLM."
note: "arXiv:2303.03378 was submitted on March 6, 2023; Google Research published its announcement blog post on March 10, 2023, and the paper appeared at ICML 2023."
sources:
  - url: https://arxiv.org/abs/2303.03378
    title: "PaLM-E: An Embodied Multimodal Language Model (arXiv)"
    primary: true
  - url: https://palm-e.github.io/
    title: "PaLM-E Project Page"
    primary: false
---

## What happened
On March 6, 2023, researchers from Google and TU Berlin submitted PaLM-E, an embodied multimodal language model that connects a pretrained language model to real-world robot perception. Rather than converting scenes into text first, PaLM-E encodes continuous inputs—such as camera images, robot state estimates, and 3D scene representations—into vectors matching the format of text tokens, forming interleaved "multimodal sentences." The authors evaluated scales including 12B, 84B, and PaLM-E-562B, which combines PaLM-540B with a 22B-parameter Vision Transformer (ViT-22B). Trained jointly across robotics, vision-language, and text tasks, the 562B generalist model achieved 66.1% on the OK-VQA visual question answering validation set while planning multi-step robot actions.

## Why it matters
PaLM-E showed that large language models can ingest raw continuous sensor data for physical planning while exhibiting positive transfer—improving on both robotics and general vision-language tasks through joint training.
