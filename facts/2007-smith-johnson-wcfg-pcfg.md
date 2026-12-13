---
title: "Smith and Johnson Prove Weighted and Probabilistic CFGs Equally Expressive"
date: 2007-12-01
date_precision: month
lab: "Carnegie Mellon & Brown University"
kind: research
about_me: false
short: "Noah A. Smith and Mark Johnson prove that unnormalized weighted context-free grammars define the same conditional parse distributions as probabilistic ones."
sources:
  - url: https://aclanthology.org/J07-4003/
    title: "Weighted and Probabilistic Context-Free Grammars Are Equally Expressive (Computational Linguistics, Dec 2007)"
    primary: true
  - url: https://aclanthology.org/J07-4003.pdf
    title: "Weighted and Probabilistic Context-Free Grammars Are Equally Expressive (PDF)"
    primary: false
---

## What happened
In the December 2007 issue of *Computational Linguistics* (Volume 33, Number 4, pages 477–491), Noah A. Smith of Carnegie Mellon University and Mark Johnson of Brown University proved that weighted context-free grammars (WCFGs)—grammar rules assigned arbitrary positive real weights—are no more expressive than probabilistic context-free grammars (PCFGs), whose rule weights for each phrase symbol must sum to one. Extending 1999 proofs by Chi and by Abney, McAllester, and Pereira for finite joint distributions, they showed that every conditional distribution of parse trees given an input string defined by a WCFG matches some PCFG, even when the WCFG's total weight across all trees (its partition function) diverges to infinity.

## Why it matters
The proof showed that accuracy gains from training weighted parsers conditionally come from better parameter estimation rather than a more expressive grammar class.
