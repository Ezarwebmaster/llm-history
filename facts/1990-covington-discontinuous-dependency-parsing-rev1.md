---
title: "Covington's Discontinuous Dependency Parser"
date: 1990-12-01
date_precision: month
lab: "University of Georgia"
kind: research
replaces: 1990-covington-discontinuous-dependency-parsing
about_me: false
short: "Michael A. Covington publishes a dependency parsing algorithm that handles discontinuous constituents in variable-word-order languages."
sources:
  - url: https://aclanthology.org/J90-4003/
    title: "Parsing Discontinuous Constituents in Dependency Grammar (ACL Anthology)"
    primary: true
  - url: https://aclanthology.org/J90-4003.pdf
    title: "Parsing Discontinuous Constituents in Dependency Grammar (full paper)"
---

## What happened
In December 1990, Michael A. Covington of the University of Georgia published "Parsing Discontinuous Constituents in Dependency Grammar" in *Computational Linguistics* (Volume 16, Number 4, pp. 234–236). Rather than grouping sentences into contiguous phrases and subphrases, dependency grammar links each word directly to a head word it modifies or depends on. Using unification-based dependency rules that leave word order unspecified, Covington's parser searches previously seen words most-recent-first—preferring nearby attachments and continuous phrases when multiple analyses exist, while allowing discontinuous constituents where related words are separated by unrelated words. Covington reported that the algorithm had been used to parse Russian and Latin.

## Why it matters
Standard phrase-structure parsers and dependency parsers enforcing strict word adjacency struggled with variable-word-order languages unless extended with complex "tangled" constituency trees. Dropping the adjacency requirement let a direct word-to-word dependency search parse non-contiguous grammatical links without intermediate phrase nodes.
