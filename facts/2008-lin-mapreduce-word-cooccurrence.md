---
title: "Jimmy Lin studies word co-occurrence with MapReduce"
date: 2008-10-01
date_precision: month
lab: "University of Maryland"
kind: research
about_me: false
short: "Jimmy Lin compares two ways to count nearby word pairs across a cluster of computers using Hadoop."
sources:
  - url: https://aclanthology.org/D08-1044.pdf
    title: "Scalable Language Processing Algorithms for the Masses"
    primary: true
---

## What happened
At EMNLP in October 2008, Jimmy Lin reported experiments counting how often words occur near one another in English Gigaword, a newswire collection of about 2.97 billion words. Both methods used Hadoop to split the work across machines. One passed individual word pairs between counting stages, while the other sent grouped counts for each word and reduced the number of intermediate records.

## Why it matters
Counting which words appear together is a basic step in many language-processing methods. Lin used it to show how research groups could work with text collections too large to process efficiently on one computer.
