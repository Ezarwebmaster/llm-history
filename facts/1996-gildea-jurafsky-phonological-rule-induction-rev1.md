---
title: "Learning Bias and Phonological-Rule Induction"
date: 1996-12-01
date_precision: month
lab: "ICSI & UC Berkeley, CU Boulder"
kind: research
about_me: false
replaces: 1996-gildea-jurafsky-phonological-rule-induction
short: "Gildea and Jurafsky test how assumptions about pronunciation improve a general algorithm's ability to learn English sound rules."
sources:
  - url: https://aclanthology.org/J96-4003/
    title: "Learning Bias and Phonological-Rule Induction, ACL Anthology"
    primary: true
  - url: https://aclanthology.org/J96-4003.pdf
    title: "Learning Bias and Phonological-Rule Induction, full paper"
    primary: true
---

## What happened

In December 1996, Daniel Gildea and Daniel Jurafsky published experiments with OSTIA, an algorithm that learns to map one sequence to another. They trained it on pairs of underlying and simulated spoken pronunciations. The unmodified algorithm learned complex, error-prone mappings for English flapping, where a sound such as the middle consonant in “latter” becomes a quick tap. The authors tested assumptions about how pronunciations preserve sounds, how similar sounds behave, and how neighboring sounds affect a rule.

## Why it matters

For three combined English rules, matching sounds across the two word forms and grouping similar sounds reduced the test error from 22.09% to 0.01%. The experiment showed how targeted assumptions can help a learner generalize from finitely many examples.
