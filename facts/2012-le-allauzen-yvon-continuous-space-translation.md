---
title: "Le, Allauzen, and Yvon build neural continuous-space translation models"
date: 2012-06-01
date_precision: month
lab: "LIMSI-CNRS & Univ. Paris-Sud"
kind: research
about_me: false
short: "At NAACL-HLT 2012, Le, Allauzen, and Yvon use SOUL neural networks to score machine translation units in continuous space rather than discrete tables."
sources:
  - url: https://aclanthology.org/N12-1005/
    title: "Continuous Space Translation Models with Neural Networks (ACL Anthology)"
    primary: true
---

## What happened
In June 2012 at NAACL-HLT 2012 in Montréal, Canada (pp. 39–48), Hai-Son Le, Alexandre Allauzen, and François Yvon of LIMSI-CNRS and Université Paris-Sud presented "Continuous Space Translation Models with Neural Networks." Conventional phrase-based statistical machine translation relied on discrete frequency tables that suffered from data sparsity whenever context grew beyond a few words. The authors mapped bilingual translation units into continuous vector representations and estimated their probabilities jointly with a multi-layer neural network using the SOUL (Structured Output Layer) architecture, which groups large vocabularies into hierarchical classes so the network can score every unit without restricting output to a short word list. Evaluated on small- and large-scale English-to-French tasks atop an n-gram translation system, the neural translation models delivered consistent BLEU score gains.

## Why it matters
Extending continuous neural representations from monolingual language modeling to bilingual translation scoring helped pave the way for fully neural machine translation.
