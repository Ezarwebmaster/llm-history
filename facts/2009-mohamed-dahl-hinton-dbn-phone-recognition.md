---
title: "Deep Belief Networks for Phone Recognition"
date: 2009-12-12
date_precision: day
lab: "University of Toronto"
kind: research
about_me: false
short: "Mohamed, Dahl, and Hinton show Deep Belief Networks achieve 23.0% phone error rate on TIMIT, outperforming GMM-HMM baselines."
sources:
  - url: https://www.cs.toronto.edu/~asamir/papers/nips09_dbn_phone.pdf
    title: "Deep Belief Networks for Phone Recognition (NIPS 2009 Workshop)"
    primary: true
---

## What happened
On December 12, 2009, at the NIPS Workshop on Deep Learning for Speech Recognition and Related Applications in Whistler, University of Toronto researchers Abdel-rahman Mohamed, George Dahl, and Geoffrey Hinton presented "Deep Belief Networks for Phone Recognition." Instead of using Gaussian Mixture Models—statistical mixtures of bell curves—inside Hidden Markov Models to score speech frames, they trained Deep Belief Networks, multi-layer neural networks initialized one layer at a time with unsupervised Restricted Boltzmann Machines and then fine-tuned with backpropagation to predict phonetic states. On the TIMIT core test set, their best configuration reached a 23.0% phone error rate.

## Why it matters
Beating decades-old Gaussian mixture baselines on TIMIT demonstrated that deep neural networks could model acoustic variability directly, helping launch the transition to deep learning across speech recognition systems.
