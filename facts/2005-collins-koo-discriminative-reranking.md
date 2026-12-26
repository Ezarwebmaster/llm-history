---
title: "Collins and Koo publish discriminative reranking for parsing"
date: 2005-03-01
date_precision: month
lab: MIT
kind: research
about_me: false
short: "Michael Collins and Terry Koo publish a Computational Linguistics study showing discriminative reranking cuts statistical parsing error by 13%."
sources:
  - url: https://aclanthology.org/J05-1003/
    title: "Discriminative Reranking for Natural Language Parsing (ACL Anthology)"
    primary: true
---

## What happened
In March 2005, *Computational Linguistics* (Vol. 31, No. 1, pp. 25–70) published "Discriminative Reranking for Natural Language Parsing" by Michael Collins and Terry Koo of MIT. Rather than relying solely on a generative statistical parser—which assigns probabilities step by step under local independence assumptions—they proposed a two-stage pipeline: generate candidate syntax trees with a baseline parser, then rerank them using a discriminative classifier (a model trained directly to tell right parses from wrong ones) over global features of the whole tree. Testing boosting and voted-perceptron algorithms with more than 500,000 parse features on Wall Street Journal Penn Treebank Section 23, their boosting reranker raised F-measure from 88.2% for Collins's 1999 baseline to 89.75%, a 13% relative reduction in error.

## Why it matters
Two-stage generate-and-rerank pipelines became a lasting pattern across natural language processing, later reappearing in search, translation, and neural response reranking.
