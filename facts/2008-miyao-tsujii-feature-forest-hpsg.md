---
title: "Miyao and Tsujii model HPSG parsing with feature forests"
date: 2008-03-01
date_precision: month
lab: "University of Tokyo & NII"
kind: research
about_me: false
short: "Miyao and Tsujii introduce feature forest models for probabilistic HPSG parsing, enabling log-linear training over packed parse forests."
sources:
  - url: https://aclanthology.org/J08-1002/
    title: "Feature Forest Models for Probabilistic HPSG Parsing (ACL Anthology)"
    primary: true
  - url: https://doi.org/10.1162/coli.2008.34.1.35
    title: "Feature Forest Models for Probabilistic HPSG Parsing (MIT Press / DOI)"
    primary: false
---

## What happened
In March 2008, *Computational Linguistics* (Vol. 34, No. 1, pp. 35–80) published "Feature Forest Models for Probabilistic HPSG Parsing" by Yusuke Miyao and Jun'ichi Tsujii of the University of Tokyo and the National Institute of Informatics (NII). Head-Driven Phrase Structure Grammar (HPSG) represents sentences using rich typed feature structures—nested attribute-value graphs—that resist standard context-free probability assumptions because overlapping constraints create dependencies across candidate parses. Miyao and Tsujii defined log-linear (maximum entropy) probability models directly over packed parse forests, compact graph structures that share common subtrees across exponentially many parses without enumerating every tree. Evaluated on Penn Treebank predicate–argument dependencies using their full feature set, the model reached 86.92% labeled precision, 86.28% labeled recall, and an 86.60% F-score.

## Why it matters
Feature forest estimation showed how discriminative, feature-rich statistical learning could scale to expressive lexicalized grammars on real-world text.
