---
title: "Kuno and Oettinger present a multiple-path syntactic analyzer"
date: 1962-08-01
date_precision: month
lab: "Harvard University"
kind: research
about_me: false
short: "Susumu Kuno and Anthony Oettinger present a predictive parser at IFIP Congress 62 that finds multiple grammatical analyses for ambiguous sentences."
sources:
  - url: https://mt-archive.net/60/IFIP-1962-Kuno.pdf
    title: "Multiple-Path Syntactic Analyzer (IFIP Congress 62)"
    primary: true
---

## What happened
At the IFIP Congress 62 in Munich (August 27 to September 1, 1962), Susumu Kuno and Anthony G. Oettinger of Harvard University presented the Multiple-Path Syntactic Analyzer. Building on Ida Rhodes's predictive analysis, the system parsed sentences left to right using a pushdown store—a stack-like memory that tracks expected grammatical structures—to trace every valid syntactic parse of an ambiguous sentence instead of stopping at one. The paper appeared in *Information Processing 1962* (North-Holland, 1963, pp. 306–311).

## Why it matters
Natural language is full of structural ambiguity, where one sentence can be parsed in several valid ways. Showing how a computer could systematically enumerate alternative parses became an early foundation for syntactic parsing in machine translation and computational linguistics.
