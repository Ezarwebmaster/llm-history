---
title: "Och and Ney publish the alignment template SMT framework"
date: 2004-12-01
date_precision: month
lab: "RWTH Aachen University"
kind: research
about_me: false
short: "Franz Josef Och and Hermann Ney publish the alignment template SMT framework in Computational Linguistics, unifying phrase translation under log-linear models."
sources:
  - url: https://aclanthology.org/J04-4002/
    title: "The Alignment Template Approach to Statistical Machine Translation (ACL Anthology)"
    primary: true
---

## What happened
In December 2004, *Computational Linguistics* (Vol. 30, No. 4, pp. 417–449) published "The Alignment Template Approach to Statistical Machine Translation" by Franz Josef Och and Hermann Ney. Extending earlier word-by-word translation models, the paper formulated phrase-based translation around alignment templates—bilingual phrase patterns pairing sequences of source and target word classes with internal word alignments to model local context and word-order shifts. Rather than relying on the older source-channel decomposition alone, the authors combined multiple scoring components—phrase translation probabilities, language models, word penalties, and reordering models—within a single log-linear framework (a weighted sum of feature functions). The system learned directly from parallel text corpora without hand-written grammar rules or syntactic parsers.

## Why it matters
The alignment template and log-linear formulation became the standard blueprint for statistical phrase-based machine translation toolkits in the decade before neural translation.
