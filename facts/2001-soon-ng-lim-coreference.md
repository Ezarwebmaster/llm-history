---
title: "Soon, Ng, and Lim apply decision trees to coreference resolution"
date: 2001-12-01
date_precision: month
lab: "DSO National Laboratories"
kind: research
about_me: false
short: "Wee Meng Soon, Hwee Tou Ng, and Daniel Chung Yong Lim show a trainable C4.5 decision tree with 12 features matches hand-built coreference systems."
sources:
  - url: https://aclanthology.org/J01-4004/
    title: "A Machine Learning Approach to Coreference Resolution of Noun Phrases (Computational Linguistics)"
    primary: true
  - url: https://doi.org/10.1162/089120101753342653
    title: "A Machine Learning Approach to Coreference Resolution of Noun Phrases (MIT Press)"
    primary: false
---

## What happened
In the December 2001 issue of Computational Linguistics (Volume 27, Number 4, pages 521–544), Wee Meng Soon, Hwee Tou Ng, and Daniel Chung Yong Lim of DSO National Laboratories in Singapore published "A Machine Learning Approach to Coreference Resolution of Noun Phrases." Coreference resolution—deciding whether two noun phrases refer to the same real-world entity—had largely depended on hand-crafted linguistic rules. Instead, the authors framed it as pairwise classification using the C4.5 decision-tree algorithm (which learns branching if-then rules from labeled examples) over just 12 surface and linguistic features, including lexical match, distance, gender, number, and semantic class. Tested on the Message Understanding Conference benchmarks, their trainable system achieved balanced F-measures of 62.6% on MUC-6 and 60.4% on MUC-7, matching contemporary rule-based systems.

## Why it matters
The paper established the standard corpus-driven baseline for coreference resolution, proving compact learned classifiers could rival manually engineered discourse rules.
