---
title: "Kaplan and Kay formalize finite-state phonological rules"
date: 1994-09-01
date_precision: month
lab: "Xerox PARC & Stanford University"
kind: research
about_me: false
short: "Ronald Kaplan and Martin Kay prove in Computational Linguistics that ordered phonological rewriting rules can compile into a single finite-state transducer."
sources:
  - url: https://aclanthology.org/J94-3001/
    title: "Regular Models of Phonological Rule Systems (ACL Anthology)"
    primary: true
  - url: https://aclanthology.org/J94-3001.pdf
    title: "Regular Models of Phonological Rule Systems (PDF)"
    primary: false
---

## What happened
In the September 1994 issue of *Computational Linguistics* (Volume 20, Number 3, pp. 331–378), Ronald M. Kaplan of Xerox PARC and Martin Kay of Xerox PARC and Stanford University published "Regular Models of Phonological Rule Systems," formalizing work they had developed since the late 1970s. Traditional linguistic grammars modeled how underlying word forms map to spoken sounds through ordered cascades of context-sensitive rewriting rules. Kaplan and Kay proved that non-cyclic phonological rules express regular relations—mappings computable by finite-state transducers, simple machines that read an input symbol sequence and emit a transformed output sequence—and showed how to compose every rule in a grammar into a single unified transducer.

## Why it matters
Compiling linguistic rules into composed finite-state machines made computational phonology and word-structure (morphological) analysis fast and bidirectional, shaping decades of tokenization, speech processing, and text-analysis pipelines.
