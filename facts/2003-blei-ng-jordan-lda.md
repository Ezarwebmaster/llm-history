---
title: "Blei, Ng, and Jordan introduce Latent Dirichlet Allocation"
date: 2003-01-01
date_precision: month
lab: "UC Berkeley & Stanford"
kind: research
about_me: false
short: "David Blei, Andrew Ng, and Michael Jordan publish Latent Dirichlet Allocation, modeling each document as a statistical mixture of hidden topics."
sources:
  - url: https://www.jmlr.org/papers/v3/blei03a.html
    title: "Latent Dirichlet Allocation (JMLR)"
    primary: true
  - url: https://www.jmlr.org/papers/volume3/blei03a/blei03a.pdf
    title: "Latent Dirichlet Allocation (PDF)"
    primary: false
---

## What happened
In January 2003, the Journal of Machine Learning Research (Vol. 3, pp. 993–1022) published "Latent Dirichlet Allocation" (LDA) by David M. Blei and Michael I. Jordan (UC Berkeley) and Andrew Y. Ng (Stanford). The paper defines a three-level hierarchical Bayesian model for text corpora: each document is a mixture of underlying topics, each topic is a probability distribution over words, and a Dirichlet prior (a distribution over proportions) governs topic blends inside unseen documents. Because exact posterior computation is intractable, the authors introduced approximate inference via variational methods and an expectation-maximization (EM) algorithm, comparing LDA against unigram mixtures and probabilistic latent semantic indexing on document modeling, text classification, and collaborative filtering.

## Why it matters
LDA became one of the most widely used probabilistic topic models in natural language processing, summarizing large text collections without labeled training data.
