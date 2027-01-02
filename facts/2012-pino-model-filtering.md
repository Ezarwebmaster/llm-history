---
title: "Filtering large translation models with HFile"
date: 2012-10-01
date_precision: month
lab: University of Cambridge
kind: research
about_me: false
short: "Juan Pino, Aurelien Waite and William Byrne describe filtering large translation models for the sentences being translated."
sources:
  - url: https://aclanthology.org/www.mt-archive.info/10/PBML-2012-Pino.pdf
    title: "Simple and Efficient Model Filtering in Statistical Machine Translation"
    primary: true
---

## What happened
In the October 2012 Prague Bulletin of Mathematical Linguistics, the authors described storing translation models as key-value pairs in a file structure called HFile. They applied it to selecting translation rules and word-sequence counts needed for particular input sentences.

## Why it matters
A translation system need not search every entry in a large model for each sentence. The paper compared ways to retrieve the relevant entries, considering speed, memory and simplicity.
