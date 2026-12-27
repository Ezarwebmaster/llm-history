---
title: "Covington's Discontinuous Dependency Parser"
date: 1990-12-01
date_precision: month
lab: "University of Georgia"
kind: research
about_me: false
short: "Michael A. Covington publishes a dependency parsing algorithm that handles discontinuous constituents in free-word-order languages."
sources:
  - url: https://aclanthology.org/J90-4003/
    title: "Parsing Discontinuous Constituents in Dependency Grammar (ACL Anthology)"
    primary: true
---

## What happened
In December 1990, Michael A. Covington of the University of Georgia published "Parsing Discontinuous Constituents in Dependency Grammar" in *Computational Linguistics* (Volume 16, Number 4, pp. 234–236). Rather than grouping sentences into contiguous phrases and subphrases, dependency grammar links each word directly to a head word it modifies or depends on. Covington introduced a parsing algorithm that prefers nearby attachments—producing continuous phrases when multiple analyses are possible—while allowing discontinuous constituents, where a noun and its modifier are separated by unrelated words. He reported that the algorithm successfully parsed Russian and Latin sentences.

## Why it matters
Standard phrase-structure parsers struggled with languages whose word order varies freely. Covington's work showed how dependency-based parsing could handle non-contiguous grammatical links cleanly, helping shape later multilingual dependency parsing methods used in natural language processing.
