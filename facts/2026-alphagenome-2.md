---
title: "AlphaGenome 2"
date: 2026-11-11
date_precision: day
lab: "Google DeepMind"
kind: model
open_weights: false
about_me: false
short: "Google DeepMind releases AlphaGenome 2, a conditional DNA model predicting gene regulation and variant effects across individual cell types and states."
sources:
  - url: https://deepmind.google/blog/alphagenome-2-deciphering-how-cells-read-dna-to-better-understand-disease/
    title: "AlphaGenome 2: Deciphering how cells read DNA to better understand disease"
    primary: true
  - url: https://doi.org/10.64898/2026.11.11.765857
    title: "AlphaGenome 2 predicts regulatory activity and variant effects across cell states (bioRxiv)"
    primary: true
  - url: https://github.com/google-deepmind/alphagenome_research
    title: "google-deepmind/alphagenome_research — GitHub"
    primary: false
---

## What happened
On November 11, 2026, Google DeepMind introduced AlphaGenome 2 alongside a bioRxiv preprint. Unlike its predecessor, which predicted activity averaged across broad tissues, AlphaGenome 2 is a conditional model: it pairs a one-million-letter (1-megabase) DNA sequence with a target tissue, cell type, or cell state to predict gene regulation at single-base resolution. Trained on over 107 million single-cell profiles across 68 human and mouse tissues, it adds chemical DNA methylation switches to readouts like gene expression and DNA accessibility, and adapts to new single-cell gene-activity measurements without retraining. Google DeepMind reports that on the TenK10K immune-cell benchmark, AlphaGenome 2 identifies causal variants in 30% of cases (up from 16%) and predicts effect direction in 43% (up from 23%). Access is via the AlphaGenome API for non-commercial research.

## Why it matters
Predicting how genetic variants act inside specific cell types helps scientists link non-coding DNA mutations to disease mechanisms and drug targets.
