---
title: "Hongyan Jing decomposes human summaries with hidden Markov models"
date: 2002-12-01
date_precision: month
lab: "Lucent Technologies, Bell Laboratories"
kind: research
about_me: false
short: "Hongyan Jing uses a hidden Markov model to trace phrases in human-written summaries back to their source document sentences."
sources:
  - url: https://aclanthology.org/J02-4006/
    title: "Using Hidden Markov Modeling to Decompose Human-Written Summaries"
    primary: true
  - url: https://aclanthology.org/J02-4006.pdf
    title: "Using Hidden Markov Modeling to Decompose Human-Written Summaries (full paper)"
  - url: https://aclanthology.org/volumes/J02-4/
    title: "Computational Linguistics, Volume 28, Number 4, December 2002"
---

## What happened
In December 2002, Hongyan Jing of Lucent Technologies, Bell Laboratories (reporting work completed at Columbia University) published a method in *Computational Linguistics* for decomposing human-written summaries against their source articles. Observing that professional abstractors edit borrowed text through operations such as sentence reduction, sentence combination, and syntactic transformation, Jing framed decomposition as finding the likeliest source-document word position for each summary word. She used a hidden Markov model—a probabilistic sequence model linking hidden document positions to observed words—decoded with the Viterbi algorithm, a dynamic-programming search for the highest-probability sequence. Evaluated across computer, telecommunications, and legal texts, the program decomposed 93.8% of 305 telecommunications summary sentences accurately.

## Why it matters
Automatically aligning human abstracts with source passages created training data for summarization systems that compress and combine sentences rather than only copying whole sentences.
