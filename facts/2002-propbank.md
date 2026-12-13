---
title: "PropBank Adds Semantic Roles to the Penn Treebank"
date: 2002-05-01
date_precision: month
lab: "University of Pennsylvania"
kind: research
about_me: false
short: "Paul Kingsbury and Martha Palmer introduce PropBank, layering verb predicate-argument roles onto the Penn Treebank's syntactic parses."
sources:
  - url: https://aclanthology.org/L02-1283/
    title: "From TreeBank to PropBank (LREC 2002, ACL Anthology)"
    primary: true
  - url: https://aclanthology.org/L02-1283.pdf
    title: "From TreeBank to PropBank (PDF)"
    primary: false
note: "LREC 2002 ran May 29–31, 2002 in Las Palmas, Canary Islands, Spain; the ACL Anthology dates the paper to May 2002."
---

## What happened
At the Third International Conference on Language Resources and Evaluation (LREC 2002) in Las Palmas, Paul Kingsbury and Martha Palmer of the University of Pennsylvania presented the Proposition Bank (PropBank). Built atop the syntactic parse trees of the million-word Penn Treebank II Wall Street Journal corpus, PropBank labels each verb's predicate-argument structure—who did what to whom—consistently across grammatical variations such as active and passive voice. Rather than relying on fine-grained dictionary senses, it groups each verb by its argument frames, assigning numbered core roles (`Arg0` typically for the initiator and `Arg1` for the affected entity) plus shared modifier tags (`ArgM`) for time, location, manner, negation, and modals, starting on a 300,000-word financial subcorpus.

## Why it matters
PropBank supplied the large-scale annotated corpus that made semantic role labeling—automatically recovering who did what to whom—a standard statistical NLP benchmark.
