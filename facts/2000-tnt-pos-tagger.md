---
title: "TnT — A Statistical Part-of-Speech Tagger"
date: 2000-04-01
date_precision: month
lab: "Saarland University"
kind: research
about_me: false
short: "Thorsten Brants presents TnT, a statistical word-class tagger matching top accuracy while labeling tens of thousands of words per second."
note: "ACL Anthology lists April 2000 for ANLP-2000, held April 29 to May 3, 2000 in Seattle, so the event is dated by month."
sources:
  - url: https://aclanthology.org/A00-1031/
    title: "TnT – A Statistical Part-of-Speech Tagger (ANLP 2000)"
    primary: true
---

## What happened
At the Sixth Applied Natural Language Processing Conference (ANLP 2000) in Seattle, Thorsten Brants of Saarland University presented TnT (Trigrams 'n' Tags), a statistical part-of-speech tagger that assigns grammatical categories such as noun or verb to words in text. TnT uses a second-order hidden Markov model—a statistical sequence model predicting each tag from the preceding two tags and word-form probabilities—paired with linear-interpolation smoothing and suffix analysis for unknown words. Brants reported 96.7% tagging accuracy on both the English Penn Treebank (edging out Ratnaparkhi's 1996 maximum-entropy tagger at 96.6%) and the German NEGRA newspaper corpus, while tagging 30,000 to 60,000 tokens per second on a Pentium 500 Linux machine.

## Why it matters
Against a shift toward slower feature-rich classifiers, TnT showed that well-smoothed Markov models could match top accuracy at speeds suited for large corpora.
