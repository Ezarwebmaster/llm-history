---
title: "C2S-Scale 27B"
date: 2025-04-17
date_precision: day
lab: Google
kind: model
open_weights: true
about_me: false
specs:
  parameters: "27B"
short: "Yale, Google Research, and DeepMind release C2S-Scale 27B, an open Gemma-2 model trained to read and reason over single-cell gene expression."
note: "Preprint 10.1101/2025.04.14.648850v1 was posted April 17, 2025; Google and Yale later updated it in October 2025 after wet-lab tests confirmed a silmitasertib and interferon hypothesis."
sources:
  - url: https://www.biorxiv.org/content/10.1101/2025.04.14.648850v1
    title: "Scaling Large Language Models for Next-Generation Single-Cell Analysis (bioRxiv)"
    primary: true
  - url: https://huggingface.co/vandijklab/C2S-Scale-Gemma-2-27B
    title: "vandijklab/C2S-Scale-Gemma-2-27B on Hugging Face"
    primary: false
---

## What happened
On April 17, 2025, researchers from Yale University's van Dijk Lab, Google Research, and Google DeepMind posted the bioRxiv preprint introducing Cell2Sentence-Scale (C2S-Scale), a family of open-weight models spanning 410M, 1B, 2B, and 27B parameters built on Pythia and Gemma-2. The flagship 27B model, released on Hugging Face under CC-BY-4.0, converts single-cell RNA sequencing measurements into "cell sentences"—plain-text lists of gene names ranked from highest to lowest expression—so a standard language model can process them alongside text prompts and metadata. It was trained on over 57 million human and mouse cells and biological text totaling more than 1 billion tokens. In an October 2025 update, the team reported wet-lab validation of a C2S-Scale hypothesis involving silmitasertib (CX-4945) and interferon to make tumors more visible to immune cells.

## Why it matters
Encoding gene expression as text lets general-purpose open language models scale to biological reasoning and experimental hypothesis generation.
