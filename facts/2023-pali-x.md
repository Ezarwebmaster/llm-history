---
title: "PaLI-X"
date: 2023-05-26
date_precision: day
lab: "Google Research"
kind: model
open_weights: false
about_me: false
specs:
  parameters: "55B"
short: "Google Research introduces PaLI-X, a 55B-parameter multilingual vision-language model scaling ViT-22B and UL2-32B across image and video tasks."
note: "arXiv:2305.18565 was submitted on May 26, 2023; the paper was later published at CVPR 2024."
sources:
  - url: https://arxiv.org/abs/2305.18565
    title: "PaLI-X: On Scaling up a Multilingual Vision and Language Model (arXiv)"
    primary: true
  - url: https://openaccess.thecvf.com/content/CVPR2024/html/Chen_PaLI-X_On_Scaling_up_a_Multilingual_Vision_and_Language_Model_CVPR_2024_paper.html
    title: "PaLI-X: On Scaling up a Multilingual Vision and Language Model (CVPR 2024)"
    primary: false
---

## What happened
On May 26, 2023, Google Research submitted the paper introducing PaLI-X, a 55-billion-parameter multilingual vision-language model. Scaling its predecessor PaLI, PaLI-X pairs a 22-billion-parameter Vision Transformer (a neural network that processes image patches) with a 32-billion-parameter UL2 encoder-decoder language backbone (which reads inputs and generates text). The team trained PaLI-X on WebLI and Episodic WebLI—clusters of related web pages—across image, document, chart, detection, and video tasks. Google reported that PaLI-X advanced state-of-the-art results across more than 20 vision-and-language benchmarks, reaching 86.1% accuracy on VQAv2 without external optical character recognition pipelines, while showing emergent few-shot in-context learning, counting, and multilingual object detection.

## Why it matters
PaLI-X showed that jointly scaling visual encoders, language backbones, and diverse task mixtures unlocks unified document, chart, video, and few-shot multimodal reasoning.
