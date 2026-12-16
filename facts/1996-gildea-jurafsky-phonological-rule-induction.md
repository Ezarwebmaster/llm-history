---
title: "Learning Bias and Phonological-Rule Induction"
date: 1996-12-01
date_precision: month
lab: "ICSI & UC Berkeley, CU Boulder"
kind: research
about_me: false
short: "Gildea and Jurafsky show that a general transducer-learning algorithm learns sound rules only when given three built-in learning biases."
note: "The ACL Anthology gives the issue as December 1996 and no day, so the event is recorded by month."
sources:
  - url: https://aclanthology.org/J96-4003/
    title: "Learning Bias and Phonological-Rule Induction (Computational Linguistics 22(4), ACL Anthology)"
    primary: true
  - url: https://aclanthology.org/J96-4003.pdf
    title: "Learning Bias and Phonological-Rule Induction (PDF)"
    primary: true
---

## What happened
In the December 1996 issue of *Computational Linguistics* (volume 22, number 4, pages 497–530), Daniel Gildea and Daniel Jurafsky asked how much a machine needs to know about language before it can learn from examples. They treated sound-change rules, such as how English speakers pronounce a "t" as a quick flap, as finite-state transducers: small machines that turn an underlying word form into its spoken form. They report that OSTIA, a general-purpose algorithm for learning such machines, could not learn simple rules like flapping. Adding three learning biases, faithfulness, community and context, let it learn several English rules compactly and accurately.

## Why it matters
It gave an early, concrete argument that learners work better with modest built-in assumptions than with none.
