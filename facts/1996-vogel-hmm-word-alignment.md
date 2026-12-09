---
title: "HMM-Based Word Alignment in Statistical Translation"
date: 1996-08-01
date_precision: month
lab: "RWTH Aachen University"
kind: research
about_me: false
short: "Stephan Vogel, Hermann Ney, and Christoph Tillmann introduce first-order HMM word alignment for statistical machine translation at COLING 1996."
sources:
  - url: https://aclanthology.org/C96-2141/
    title: "HMM-Based Word Alignment in Statistical Translation (COLING 1996)"
    primary: true
  - url: https://aclanthology.org/C96-2/
    title: "COLING 1996 Volume 2: The 16th International Conference on Computational Linguistics"
    primary: false
note: "ACL Anthology lists August 1996 for COLING 1996 Volume 2 (pp. 836–841), held August 5–9, 1996 in Copenhagen, Denmark, so the event is dated by month."
---

## What happened
In August 1996, at the 16th International Conference on Computational Linguistics (COLING 1996) in Copenhagen, Stephan Vogel, Hermann Ney, and Christoph Tillmann of RWTH Aachen University presented "HMM-Based Word Alignment in Statistical Translation" (Volume 2, pages 836–841). Earlier baselines, IBM Models 1 and 2, aligned words across translated sentences independently or by absolute sentence position. Instead, the authors used a first-order hidden Markov model—a statistical sequence model tracking step-by-step state transitions—making each word's alignment probability depend on its relative jump distance from the preceding aligned word, trained with Expectation-Maximization and decoded via Viterbi search. Tested on bilingual corpora including German–English Verbmobil dialogues, it yielded lower alignment perplexity (sharper alignment predictions) and smoother phrase mappings than zero-order baselines.

## Why it matters
Modeling relative word jumps captured how neighboring words move together across languages, making first-order HMM alignment a core building block of statistical translation toolkits such as GIZA++.
