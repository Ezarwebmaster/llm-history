---
title: "Baroni and Lenci propose Distributional Memory for corpus-based semantics"
date: 2010-12-01
date_precision: month
lab: "University of Trento & Pisa"
kind: research
about_me: false
short: "Marco Baroni and Alessandro Lenci introduce Distributional Memory, a single corpus-derived tensor framework for multiple semantic tasks."
sources:
  - url: https://aclanthology.org/J10-4006/
    title: "Distributional Memory: A General Framework for Corpus-Based Semantics"
    primary: true
---

## What happened
In the December 2010 issue of *Computational Linguistics*, Marco Baroni (University of Trento) and Alessandro Lenci (University of Pisa) introduced Distributional Memory, a general framework for corpus-based semantics. Instead of building a separate vector space for each task, the method extracts statistics once from text and stores weighted word–link–word tuples in a third-order tensor (a three-dimensional table connecting word pairs through typed links such as syntactic dependencies). Task-specific matrices are then derived from that shared tensor for synonym discovery, word similarity, concept categorization, and selectional preferences.

## Why it matters
Distributional Memory showed that one general representation learned from text could serve many semantic tasks, prefiguring shared pretrained representations in neural language models. The paper won the ACL 2020 Test of Time Award.
