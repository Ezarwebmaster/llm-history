---
title: "CoNLL 2008 Shared Task benchmarks joint syntactic and semantic parsing"
date: 2008-08-01
date_precision: month
lab: "Surdeanu and collaborators"
kind: research
about_me: false
short: "The CoNLL 2008 Shared Task evaluates 22 teams on jointly parsing English syntactic dependencies and PropBank and NomBank semantic roles."
sources:
  - url: https://aclanthology.org/W08-2121/
    title: "The CoNLL 2008 Shared Task on Joint Parsing of Syntactic and Semantic Dependencies (ACL Anthology)"
    primary: true
---

## What happened
In August 2008 in Manchester, England, the Twelfth Conference on Computational Natural Language Learning (CoNLL 2008) hosted a shared task organized by Mihai Surdeanu, Richard Johansson, Adam Meyers, Lluís Màrquez, and Joakim Nivre to evaluate joint parsing of syntactic and semantic dependencies (ACL Anthology W08-2121, pp. 159–177). By converting Penn Treebank constituency parses into dependency trees and merging verbal roles from PropBank with nominal roles from NomBank, the benchmark required systems to predict both grammatical relations and semantic predicate–argument structure in one representation. Across closed and open resource tracks, 22 teams submitted entries (19 closed, 5 open). Richard Johansson and Pierre Nugues of Lund University achieved the highest combined score at 85.49 labeled macro F1 on the WSJ and Brown test corpus.

## Why it matters
Unifying syntactic parsing and semantic role labeling into a single dependency benchmark accelerated research on joint structured prediction for natural language understanding.
