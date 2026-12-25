---
title: "Younger publishes cubic-time parsing for context-free languages"
date: 1967-02-01
date_precision: month
lab: General Electric
kind: research
about_me: false
short: "Daniel H. Younger publishes an O(n^3) bottom-up algorithm for recognizing and parsing any context-free language, now known as the CYK algorithm."
sources:
  - url: https://doi.org/10.1016/S0019-9958(67)80007-X
    title: "Recognition and Parsing of Context-Free Languages in Time n^3 (Information and Control, Vol. 10, No. 2)"
    primary: true
  - url: https://en.wikipedia.org/wiki/CYK_algorithm
    title: "CYK algorithm (Wikipedia)"
    primary: false
---

## What happened
In the February 1967 issue of *Information and Control*, Daniel H. Younger of the General Electric Research and Development Center in Schenectady, New York, published "Recognition and Parsing of Context-Free Languages in Time n^3". The paper presents a bottom-up dynamic programming algorithm (a method that stores answers to smaller subproblems in a table to avoid redoing work) for context-free grammars—formal rewriting rules describing sentence structure—written in Chomsky normal form, where each rule splits into two symbols or one word. By filling a triangular recognition table over all substrings, it checks whether a string of length n belongs to the language and builds its parse in cubic time. Independently discovered by John Cocke and Tadao Kasami, it became known as the CYK (or CKY) algorithm.

## Why it matters
Cubic-time chart parsing became a standard backbone for syntactic parsers in computational linguistics and probabilistic grammar models.
