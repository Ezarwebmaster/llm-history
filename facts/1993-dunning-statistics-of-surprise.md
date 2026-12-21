---
title: "Dunning proposes a likelihood-ratio test for rare words in text"
date: 1993-03-01
date_precision: month
lab: New Mexico State University
kind: research
about_me: false
short: "Ted Dunning argues that common statistical tests mislead on rare words and proposes a likelihood-ratio measure for text analysis."
sources:
  - url: https://aclanthology.org/J93-1003/
    title: "Accurate Methods for the Statistics of Surprise and Coincidence (ACL Anthology)"
    primary: true
  - url: https://aclanthology.org/J93-1003.pdf
    title: "Accurate Methods for the Statistics of Surprise and Coincidence (PDF)"
    primary: false
---

## What happened
In the March 1993 issue of Computational Linguistics, Ted Dunning argued that many statistical tests used on text assume word counts follow a normal (bell-curve) distribution. He wrote that this assumption breaks down for rare events, which make up a large share of real text. He described a measure based on likelihood ratios, which compare how well two explanations fit the counts, and said it works with relatively small samples. He reported it had been used to find composite terms and domain-specific terms.

## Why it matters
Counting which words appear together is a basic step in building language models. Dunning's paper gave researchers a way to judge such counts when the words are rare.
