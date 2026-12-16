---
title: "Oflazer tests a rule-based way to map grammatical links in Turkish"
date: 2003-12-01
date_precision: month
lab: Sabancı University
kind: research
about_me: false
short: "Kemal Oflazer explores how far a preference for short links between words can go in picking a grammatical reading of a Turkish sentence."
sources:
  - url: https://aclanthology.org/J03-4001/
    title: "Dependency Parsing with an Extended Finite-State Approach"
    primary: true
  - url: https://aclanthology.org/J03-4001.pdf
    title: "Full paper in Computational Linguistics, December 2003"
---

## What happened
In the December 2003 issue of *Computational Linguistics*, Kemal Oflazer described a program that made repeated passes over a sentence to link related words, such as a verb and its object. Rules filtered out arrangements with crossing links. The program could keep several possible readings of the same sentence.

## Why it matters
That left a practical question. Which reading should come first? Oflazer tried adding up the distances between linked words. For over 48% of the Turkish sentences tested, the correct reading was among those with the shortest total distance. Several readings could tie for first place.
