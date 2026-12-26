---
title: "Rush and colleagues introduce dual decomposition for NLP inference"
date: 2010-10-01
date_precision: month
lab: MIT
kind: research
about_me: false
short: "MIT researchers introduce dual decomposition at EMNLP 2010, combining modular NLP models via linear programming relaxations for exact structured inference."
sources:
  - url: https://aclanthology.org/D10-1001/
    title: "On Dual Decomposition and Linear Programming Relaxations for Natural Language Processing (ACL Anthology)"
    primary: true
---

## What happened
In October 2010 at EMNLP in Cambridge, Massachusetts, MIT researchers Alexander M. Rush, David Sontag, Michael Collins, and Tommi Jaakkola published "On Dual Decomposition and Linear Programming Relaxations for Natural Language Processing" (ACL Anthology D10-1001, pp. 1–11). The paper introduced dual decomposition—a technique that splits a hard global decoding problem into simpler sub-problems solved by standard dynamic-programming oracles and iteratively updates penalties to force agreement between them—as a general framework for structured NLP inference. The algorithm provably solves a linear programming relaxation (a continuous approximation of a discrete optimization problem) and yields exact optimality certificates whenever the sub-problems agree. The authors demonstrated the method on Penn Treebank benchmarks by combining two lexicalized parsers and jointly decoding a lexicalized parser with a trigram part-of-speech tagger.

## Why it matters
Dual decomposition enabled NLP systems to combine interacting linguistic models with exact optimality guarantees instead of relying solely on approximate heuristic search.
