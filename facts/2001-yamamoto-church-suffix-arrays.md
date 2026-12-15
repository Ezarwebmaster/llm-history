---
title: "Suffix arrays for corpus n-gram statistics"
date: 2001-03-01
date_precision: month
lab: "University of Tsukuba & AT&T Labs"
kind: research
about_me: false
short: "Mikio Yamamoto and Kenneth Church show how suffix arrays compute term and document frequencies for arbitrarily long word sequences across large corpora."
sources:
  - url: https://aclanthology.org/J01-1001/
    title: "Using Suffix Arrays to Compute Term Frequency and Document Frequency for All Substrings in a Corpus (Computational Linguistics, March 2001)"
    primary: true
  - url: https://aclanthology.org/J01-1001.pdf
    title: "Using Suffix Arrays to Compute Term Frequency and Document Frequency for All Substrings in a Corpus (PDF)"
    primary: false
---

## What happened
In the March 2001 issue of *Computational Linguistics*, Mikio Yamamoto (University of Tsukuba) and Kenneth W. Church (AT&T Labs-Research) showed how to compute corpus statistics for arbitrarily long sequences instead of stopping at short pairs or triples. Building on suffix arrays—sorted indexes of every starting position in a text—they grouped repeated substrings into equivalence classes defined by their longest common prefixes, avoiding the quadratic cost of counting every substring separately. They ran the method on 50 million English words from the *Wall Street Journal* and 216 million Japanese characters from the *Mainichi Shimbun* to compute term frequency, document frequency, mutual information, and Residual Inverse Document Frequency (RIDF), which scores phrases appearing in fewer documents than chance predicts.

## Why it matters
Scaling frequency counting beyond short n-grams gave statistical language processing an exact, practical index for extracting multi-word expressions across large text collections.
