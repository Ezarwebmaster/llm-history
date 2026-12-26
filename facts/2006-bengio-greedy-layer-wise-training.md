---
title: "Bengio et al. analyze greedy layer-wise pretraining for deep networks"
date: 2006-12-01
date_precision: month
lab: "University of Montreal"
kind: research
about_me: false
short: "At NIPS 2006, Bengio and colleagues show greedy layer-wise unsupervised pretraining helps deep neural networks reach better optima and generalization."
sources:
  - url: https://proceedings.neurips.cc/paper/2006/hash/5da3d548d0a3d46399e5a1b32d56d780-Abstract.html
    title: "Greedy Layer-Wise Training of Deep Networks (NIPS 2006)"
    primary: true
---

## What happened
In December 2006 at NIPS 2006 in Vancouver, Yoshua Bengio, Pascal Lamblin, Dan Popovici, and Hugo Larochelle of the University of Montreal presented "Greedy Layer-Wise Training of Deep Networks." Standard gradient-based training of deep multi-layer networks from random weights frequently stalled in poor solutions, leaving shallow models dominant. Building on Geoffrey Hinton's layer-wise algorithm for Deep Belief Networks (generative stacks of hidden layers trained one layer at a time without labels), the authors studied the approach empirically, tested variants including continuous-input models, and examined supervised extensions. Their experiments supported the view that unsupervised layer-wise training mainly aids optimization by placing weights near a good local minimum, yielding distributed, higher-level representations that improve generalization.

## Why it matters
Along with Hinton's 2006 work, the paper helped revive deep neural networks by offering a practical recipe for training multi-layer models before modern normalization and residual techniques arrived.
