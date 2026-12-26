---
title: "Erhan et al. explain why unsupervised pretraining helps deep networks"
date: 2009-04-16
date_precision: day
lab: "University of Montreal & Google"
kind: research
about_me: false
short: "At AISTATS 2009, Erhan et al. show unsupervised pretraining acts like a regularizer, guiding deep networks toward basins of attraction that generalize better."
sources:
  - url: https://proceedings.mlr.press/v5/erhan09a.html
    title: "The Difficulty of Training Deep Architectures and the Effect of Unsupervised Pre-Training (AISTATS 2009)"
    primary: true
---

## What happened
From April 16 to 18, 2009, at the 12th International Conference on Artificial Intelligence and Statistics (AISTATS 2009) in Clearwater Beach, Florida, Dumitru Erhan, Pierre-Antoine Manzagol, Yoshua Bengio, Samy Bengio, and Pascal Vincent presented "The Difficulty of Training Deep Architectures and the Effect of Unsupervised Pre-Training" (PMLR Vol. 5, pp. 153–160). Studying deep belief networks and stacked autoencoders—multi-layer neural networks initialized one layer at a time without labels—on MNIST handwritten digits and synthetic Shapesets, they tested why random initialization struggled in deep networks. Their experiments showed unsupervised pretraining acts as a regularizer and robust initializer, steering gradient descent into basins of attraction (regions of parameter space) that generalize better and depend less on random starting weights.

## Why it matters
Clarifying that pretraining improved generalization rather than just fitting training loss shaped how researchers understood deep representation learning.
