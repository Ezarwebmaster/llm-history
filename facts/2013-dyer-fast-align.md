---
title: "A Simple, Fast, and Effective Reparameterization of IBM Model 2"
date: 2013-06-01
date_precision: month
lab: "Carnegie Mellon University"
kind: research
about_me: false
short: "Dyer, Chahuneau, and Smith reparameterize IBM Model 2 into a diagonal-biased word aligner that trains ten times faster than IBM Model 4."
sources:
  - url: https://aclanthology.org/N13-1073/
    title: "A Simple, Fast, and Effective Reparameterization of IBM Model 2 (NAACL-HLT 2013, ACL Anthology)"
    primary: true
  - url: https://aclanthology.org/N13-1073.pdf
    title: "A Simple, Fast, and Effective Reparameterization of IBM Model 2 (PDF)"
    primary: false
---

## What happened
At NAACL-HLT 2013 in Atlanta in June 2013, Carnegie Mellon University researchers Chris Dyer, Victor Chahuneau, and Noah A. Smith introduced a compact version of IBM Model 2, a statistical model for word alignment—pairing source words with their translations in parallel text. Instead of storing large probability tables for every absolute word position, they used a log-linear formula (an exponential scoring rule) with a diagonal-tension parameter and a null-alignment probability favoring words at similar relative positions. Algebraic simplifications kept iterative Expectation-Maximization training exact, letting their open-source `fast_align` implementation run ten times faster than IBM Model 4 while matching or beating it on large-scale Arabic-, Chinese-, and French-to-English translation benchmarks.

## Why it matters
Speeding up word alignment by an order of magnitude without losing translation accuracy made `fast_align` a standard foundation for statistical translation and cross-lingual language pipelines.
