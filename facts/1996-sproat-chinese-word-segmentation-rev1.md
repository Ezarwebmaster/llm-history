---
title: "Stochastic finite-state word segmentation for Chinese"
date: 1996-09-01
date_precision: month
lab: "Bell Laboratories & Cambridge"
kind: research
about_me: false
replaces: 1996-sproat-chinese-word-segmentation
short: "Sproat, Shih, Gale, and Chang publish a statistical method for splitting Chinese text into words in Computational Linguistics."
sources:
  - url: https://aclanthology.org/J96-3004/
    title: "A Stochastic Finite-State Word-Segmentation Algorithm for Chinese (ACL Anthology)"
    primary: true
  - url: https://aclanthology.org/J96-3004.pdf
    title: "A Stochastic Finite-State Word-Segmentation Algorithm for Chinese (full paper)"
  - url: https://arxiv.org/abs/cmp-lg/9405008
    title: "A Stochastic Finite-State Word-Segmentation Algorithm for Chinese (1994 conference version)"
note: "Affiliations follow the 1996 article, which places Nancy Chang at the University of Cambridge. The May 1994 conference version listed her at Harvard University and the others at AT&T Bell Laboratories."
---

## What happened
In September 1996, Richard Sproat, Chilin Shih and William Gale of Bell Laboratories, with Nancy Chang of the University of Cambridge, published a method for splitting Chinese text into words. Chinese puts no spaces between words, so a program must work out where each one ends.

Theirs used weighted finite-state transducers, networks of simple steps that turn characters into possible words and give each a cost. It handled dictionary words, words built from them, personal names and foreign names. It also supplied pronunciations, since its main intended use was reading text aloud.

## Why it matters
Finding the words is the first step in processing Chinese text. The authors compared their system with several human judges, who did not always agree. They concluded that a single accuracy score, which assumes one correct answer, should be mistrusted.
