---
title: "A Convolutional Neural Network for Modelling Sentences"
date: 2014-04-08
date_precision: day
lab: "University of Oxford"
kind: research
about_me: false
short: "Oxford researchers introduce the Dynamic Convolutional Neural Network, modeling variable-length sentences via dynamic k-max pooling without parse trees."
sources:
  - url: https://arxiv.org/abs/1404.2188
    title: "A Convolutional Neural Network for Modelling Sentences (arXiv:1404.2188)"
    primary: true
  - url: https://aclanthology.org/P14-1062/
    title: "A Convolutional Neural Network for Modelling Sentences (ACL 2014)"
    primary: true
note: "Submitted to arXiv on April 8, 2014 (v1, its sole arXiv version) and presented at ACL 2014 in June 2014 (pp. 655–665); kept the first public arXiv date."
---

## What happened
On April 8, 2014, Nal Kalchbrenner, Edward Grefenstette, and Phil Blunsom at the University of Oxford posted "A Convolutional Neural Network for Modelling Sentences" on arXiv. They introduced the Dynamic Convolutional Neural Network (DCNN), which maps a sentence of any length to a fixed-size vector without an external syntactic parse tree. The architecture alternates wide one-dimensional convolutions—sliding filters across word embeddings—with dynamic k-max pooling, an operation that selects the k highest feature values at each layer in their original sequence order, scaling k with sentence length and depth. The authors reported 86.8% binary and 48.5% five-class sentiment accuracy on the Stanford Sentiment Treebank, plus 93.0% accuracy on six-way TREC question classification.

## Why it matters
Capturing sentence structure through layered convolutions and order-preserving pooling without parsers established convolutional networks as a fast, language-independent tool for text classification.
