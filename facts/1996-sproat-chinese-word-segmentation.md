---
title: "Stochastic finite-state word segmentation for Chinese"
date: 1996-09-01
date_precision: month
lab: "AT&T Bell Laboratories & Harvard"
kind: research
about_me: false
short: "Sproat, Shih, Gale, and Chang publish a weighted finite-state Chinese word segmenter in Computational Linguistics."
sources:
  - url: https://aclanthology.org/J96-3004/
    title: "A Stochastic Finite-State Word-Segmentation Algorithm for Chinese (ACL Anthology)"
    primary: true
  - url: https://arxiv.org/abs/cmp-lg/9405008
    title: "A Stochastic Finite-State Word-Segmentation Algorithm for Chinese (cmp-lg preprint)"
    primary: false
note: "Dated to the September 1996 journal issue (Computational Linguistics 22(3)); an earlier preprint appeared in May 1994 as cmp-lg/9405008."
---

## What happened
In the September 1996 issue of *Computational Linguistics* (volume 22, issue 3, pages 377–404), Richard W. Sproat, Chilin Shih, and William Gale of AT&T Bell Laboratories, together with Nancy Chang of Harvard University, published a stochastic finite-state algorithm for splitting continuous Chinese text into words. Because Chinese writing puts no spaces between words, their system uses weighted finite-state transducers—probabilistic state machines that map character sequences to weighted word candidates—to recognize dictionary entries, productively derived words, and personal names via a class-based model. Motivated by Mandarin text-to-speech synthesis, it also produces pronunciations and is evaluated against human segmentation judgments.

## Why it matters
The work showed how probabilistic finite-state models can jointly handle word boundaries, unknown names, and pronunciation while accounting for ambiguity even human annotators disagree on.
