---
title: "T5Gemma 1.0"
date: 2025-07-09
date_precision: day
lab: Google DeepMind
kind: model
open_weights: true
about_me: false
replaces: 2025-t5gemma-1-0
short: "Google releases T5Gemma, a collection of open-weight models that includes versions adapted from Gemma 2 to use a separate encoder and decoder."
sources:
  - url: https://developers.googleblog.com/en/t5gemma/
    title: "T5Gemma: A new collection of encoder-decoder Gemma models"
    primary: true
  - url: https://arxiv.org/abs/2504.06225
    title: "Encoder-Decoder Gemma: Improving the Quality-Efficiency Trade-Off via Adaptation"
  - url: https://huggingface.co/google/t5gemma-2b-2b-ul2
    title: "Google's T5Gemma 2B-2B model card"
---

## What happened
On July 9, 2025, Google announced T5Gemma. It adapted pretrained Gemma 2 weights to a design in which one part, the encoder, reads the input and another, the decoder, generates the output. The release included pretrained and instruction-tuned versions, a variant with a larger encoder than decoder, and newly trained models the size of earlier T5 variants. Google linked to downloadable weights on Hugging Face and Kaggle and to hosted model access on Vertex AI.

## Why it matters
The design lets developers allocate more of a model's capacity to reading the input while keeping the part that generates text smaller. On the GSM8K math benchmark, Google reported higher accuracy for T5Gemma 9B-9B than for Gemma 2 9B, with similar response time.
