---
title: "Yuret and Yatbaz model word sense disambiguation with a noisy channel"
date: 2010-03-01
date_precision: month
lab: "Koç University"
kind: research
about_me: false
short: "Deniz Yuret and Mehmet Ali Yatbaz introduce an unsupervised noisy channel model using Web 1T 5-grams and WordNet to disambiguate word senses."
sources:
  - url: https://aclanthology.org/J10-1004/
    title: "The Noisy Channel Model for Unsupervised Word Sense Disambiguation (ACL Anthology)"
    primary: true
  - url: https://doi.org/10.1162/coli.2010.36.1.36103
    title: "The Noisy Channel Model for Unsupervised Word Sense Disambiguation (MIT Press)"
    primary: false
---

## What happened
In March 2010, Deniz Yuret and Mehmet Ali Yatbaz of Koç University published "The Noisy Channel Model for Unsupervised Word Sense Disambiguation" in *Computational Linguistics* (36(1):111–127). Addressing word sense disambiguation—choosing an ambiguous word's intended meaning in context—without sense-tagged corpora, they modeled context as a noisy channel transmitting meaning through a word. Their model pairs context-independent word-given-sense probabilities from WordNet with sense probabilities from a statistical language model trained on Google's untagged Web 1T 5-gram corpus, grouping senses internally into coarse semantic classes. On noun all-words tasks, 135 semantic classes reached 69.8% accuracy on SemEval-2007 (beating the best supervised system's 68.6% on that subset), with tuned class-granularity bounds of 80.1% on SensEval-2, 77.4% on SensEval-3, and 79.2% on SemEval-2007.

## Why it matters
The work showed that large untagged web n-gram language models combined with lexical hierarchies could rival supervised word sense disambiguation systems.
