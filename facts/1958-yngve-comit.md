---
title: "Yngve introduces COMIT for mechanical translation"
date: 1958-07-01
date_precision: month
lab: "MIT"
kind: research
about_me: false
short: "Victor Yngve publishes COMIT, an automatic programming language designed so linguists can write machine translation rules directly."
sources:
  - url: https://aclanthology.org/www.mt-archive.info/50/MT-1958-Yngve.pdf
    title: "A Programming Language for Mechanical Translation (Mechanical Translation, Vol. 5, No. 1)"
    primary: true
  - url: https://en.wikipedia.org/wiki/COMIT
    title: "COMIT - Wikipedia"
    primary: false
---

## What happened
In the July 1958 issue of *Mechanical Translation* (Vol. 5, No. 1, pp. 25–41), Victor H. Yngve of the Massachusetts Institute of Technology published "A Programming Language for Mechanical Translation," presenting COMIT. At the time, linguists researching machine translation had to rely on expert programmers to hand-code every experiment into machine instructions for digital computers. Yngve designed COMIT as a special-purpose notation and automatic programming system—being compiled for the IBM 704 by the MIT Computation Center—that let linguists directly specify pattern-matching and rewrite rules for analyzing, synthesizing, and translating sentences, including constituent structure, transformations, and recursive rules. Each COMIT rule combined pattern matching, replacement, workspace routing, and control flow so linguists could test grammatical hypotheses without writing low-level code.

## Why it matters
COMIT became the first string-processing programming language for computational linguistics and influenced later pattern-oriented languages such as SNOBOL.
