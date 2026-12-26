---
title: "Schütze introduces Automatic Word Sense Discrimination"
date: 1998-03-01
date_precision: month
lab: "Xerox Palo Alto Research Center"
kind: research
about_me: false
short: "Hinrich Schütze publishes Automatic Word Sense Discrimination, inducing word senses from raw text by clustering second-order context vectors."
sources:
  - url: https://aclanthology.org/J98-1004/
    title: "Automatic Word Sense Discrimination (Computational Linguistics)"
    primary: true
---

## What happened
In March 1998, Hinrich Schütze published "Automatic Word Sense Discrimination" in *Computational Linguistics* (volume 24, number 1, pages 97–123). Instead of relying on hand-crafted dictionaries or labeled sense inventories, Schütze introduced context-group discrimination, an unsupervised method that learns word senses directly from raw text. Each word is mapped to a continuous vector built from corpus co-occurrence counts and compressed with singular value decomposition (a matrix factorization that folds noisy dimensions into a compact "Word Space"). Each occurrence of an ambiguous word is then represented by a second-order context vector—averaging the vectors of neighboring words—and clustered into groups corresponding to distinct senses. Tested on *New York Times* News Service text using naturally ambiguous words and artificially merged pseudowords, the algorithm separated meanings without manual labels.

## Why it matters
Modeling word meanings in context as continuous vectors anticipated modern contextual word embeddings and later won the ACL 25-Year Test of Time Paper Award.
