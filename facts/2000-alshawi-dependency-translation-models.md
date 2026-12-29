---
title: "AT&T Labs learns dependency translation models from parallel text"
date: 2000-03-01
date_precision: month
lab: "AT&T Labs"
kind: research
about_me: false
short: "AT&T Labs researchers train translation models that learn how to rearrange words around corresponding grammatical heads."
sources:
  - url: https://aclanthology.org/J00-1004/
    title: "Learning Dependency Translation Models as Collections of Finite-State Head Transducers"
    primary: true
  - url: https://aclanthology.org/J00-1004.pdf
    title: "Learning Dependency Translation Models (full paper)"
---

## What happened
In March 2000, Hiyan Alshawi, Shona Douglas and Srinivas Bangalore described a machine translation method that learns from paired examples without manually labeled grammar. It uses word correlations to align the examples and learns weighted rules that translate outward from corresponding headwords, such as the verbs around which clauses are organized. The authors tested the method on English-to-Spanish and English-to-Japanese translation.

## Why it matters
Translating around a headword gives the system a way to move related words when the two languages order them differently. The paper shows how to learn these rules from examples.
