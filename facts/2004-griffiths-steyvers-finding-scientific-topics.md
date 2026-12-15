---
title: "Gibbs sampling for probabilistic topic models"
date: 2004-04-06
date_precision: day
lab: "Stanford University & UC Irvine"
kind: research
about_me: false
short: "Thomas Griffiths and Mark Steyvers introduce Gibbs sampling for Latent Dirichlet Allocation, scaling statistical topic modeling to large text corpora."
sources:
  - url: https://pmc.ncbi.nlm.nih.gov/articles/PMC387300/
    title: "Finding scientific topics (PNAS, April 2004, PubMed Central)"
    primary: true
  - url: https://www.pnas.org/doi/10.1073/pnas.0307752101
    title: "Finding scientific topics (PNAS, Vol. 101, Suppl. 1)"
    primary: false
note: "Published online February 10, 2004, ahead of the April 6, 2004 PNAS print supplement (Vol. 101, Suppl. 1, pp. 5228-5235); dated to the official journal issue date."
---

## What happened
In the April 6, 2004 *Proceedings of the National Academy of Sciences* supplement (published online February 10, 2004), Thomas L. Griffiths (Stanford University) and Mark Steyvers (UC Irvine) presented a practical inference algorithm for Latent Dirichlet Allocation—a statistical model that treats each document as a mixture of hidden topics and each topic as a distribution over words. By analytically integrating out the continuous document-topic and topic-word parameters, they used Gibbs sampling—a Markov chain Monte Carlo resampling method—to infer each word's topic assignment directly. Tested on 28,154 *PNAS* abstracts from 1991 to 2001 across a 20,551-word vocabulary, the method selected 300 topics that matched scientific disciplines and tracked rising "hot topics."

## Why it matters
Simple Gibbs sampling made Bayesian topic modeling practical at scale, turning it into a standard way to analyze large unlabeled text collections before neural embeddings took over.
