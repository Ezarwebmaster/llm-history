---
title: "Abney gives feature-rich grammars sound probabilities"
date: 1997-12-01
date_precision: month
lab: "AT&T Laboratories"
kind: research
about_me: false
short: "Steven Abney publishes a method for learning probabilities for attribute-value grammars, which describe words by features such as number."
sources:
  - url: https://aclanthology.org/J97-4005/
    title: "Stochastic Attribute-Value Grammars (ACL Anthology)"
    primary: true
  - url: https://aclanthology.org/J97-4005.pdf
    title: "Stochastic Attribute-Value Grammars (full paper)"
note: "Dated to the December 1997 issue of Computational Linguistics (23(4), pages 597–618)."
---

## What happened
In December 1997, Steven Abney of AT&T Laboratories published "Stochastic Attribute-Value Grammars" in *Computational Linguistics*. These grammars attach features to words and phrases and require some of them to match. Abney showed that simply counting how often each rule is used, which works for simpler grammars, generally gives the wrong probabilities here, because parts of a sentence depend on each other.

He instead scored whole sentence structures with weighted features, adapting a method by Della Pietra, Della Pietra and Lafferty. Because the exact sums are hard to compute, the method estimates them from random samples.

## Why it matters
Linguists favoured these richer grammars, but statistical work relied on simpler ones. Abney offered a way to join the two. He left a question open: random sampling is slow, and he said it remained to be shown whether the approach would be practical.
