---
title: "TnT — A Statistical Part-of-Speech Tagger"
date: 2000-04-01
date_precision: month
lab: "Saarland University"
kind: research
about_me: false
replaces: 2000-tnt-pos-tagger
short: "Thorsten Brants reports that TnT labels words by grammatical role with 96.7% accuracy in separate tests on German and English newspaper text."
sources:
  - url: https://aclanthology.org/A00-1031/
    title: "TnT – A Statistical Part-of-Speech Tagger"
    primary: true
  - url: https://aclanthology.org/A00-1031.pdf
    title: "Thorsten Brants, TnT, pages 224–231"
  - url: https://aclanthology.org/A00-1000.pdf
    title: "Sixth Applied Natural Language Processing Conference, proceedings cover and preface"
note: "The ACL Anthology dates the paper to April 2000. The proceedings cover gives April 29 to May 4 for the conference in Seattle."
---

## What happened
Thorsten Brants of Saarland University described TnT (Trigrams’n’Tags), a program that decides whether a word is a noun, verb or another part of speech. It weighs how often a word takes each label and how likely that label is to follow the previous two. It uses word endings to help classify unfamiliar words.

Brants reported 96.7% accuracy on both the German NEGRA collection and the English Penn Treebank. On a Pentium 500 running Linux, TnT processed 30,000 to 60,000 tokens per second, including time spent reading and writing files.

## Why it matters
A fast, simple model could rival more complex approaches. Brants cautioned that the small gap between his English result and Adwait Ratnaparkhi’s 96.6% was hard to interpret. Brants averaged ten trials, while Ratnaparkhi used a single test split.
