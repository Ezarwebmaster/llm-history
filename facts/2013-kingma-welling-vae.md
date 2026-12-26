---
title: "Kingma and Welling introduce Variational Autoencoders"
date: 2013-12-20
date_precision: day
lab: University of Amsterdam
kind: research
about_me: false
short: "Diederik Kingma and Max Welling propose Variational Autoencoders and the reparameterization trick for training deep generative models with backpropagation."
sources:
  - url: https://arxiv.org/abs/1312.6114
    title: "Auto-Encoding Variational Bayes (arXiv)"
    primary: true
---

## What happened
On December 20, 2013, Diederik P. Kingma and Max Welling of the University of Amsterdam posted "Auto-Encoding Variational Bayes" to arXiv (later presented at ICLR 2014). The paper introduced the Variational Autoencoder (VAE)—a neural network that encodes inputs into probability distributions over hidden latent variables and decodes samples back into data—together with the Stochastic Gradient Variational Bayes (SGVB) estimator. Previously, random sampling inside a neural network blocked gradient flow during training. Kingma and Welling resolved this with the reparameterization trick, expressing each random sample as a differentiable function of learned distribution parameters and an independent noise variable. This allowed the evidence lower bound (ELBO), a training objective for probabilistic models, to be optimized directly with standard stochastic gradient descent.

## Why it matters
The reparameterization trick made deep latent-variable generative models straightforward to train with backpropagation, shaping later neural sequence, speech, and diffusion architectures.
