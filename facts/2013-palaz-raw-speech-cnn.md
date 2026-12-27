---
title: "Learning speech features directly from raw audio"
date: 2013-04-03
date_precision: day
lab: "Palaz and collaborators"
kind: research
about_me: false
short: "Palaz and colleagues study neural networks that learn speech-sound features directly from raw audio."
sources:
  - url: https://arxiv.org/abs/1304.1018
    title: "Estimating Phoneme Class Conditional Probabilities from Raw Speech Signal using Convolutional Neural Networks"
    primary: true
---

## What happened
Dimitri Palaz, Ronan Collobert and Mathew Magimai-Doss posted a study of convolutional neural networks, which learn patterns over local portions of a signal, for estimating speech sound probabilities from raw audio. On the TIMIT phoneme recognition task, their approach achieved comparable or better performance than a conventional system using manually designed spectral features.

## Why it matters
The work showed that a network could learn useful speech features from the signal itself, reducing reliance on separately designed feature extraction.
