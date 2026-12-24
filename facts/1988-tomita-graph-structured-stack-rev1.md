---
title: "Tomita details the graph-structured stack for natural language parsing"
date: 1988-06-01
date_precision: month
lab: "Carnegie Mellon University"
kind: research
about_me: false
replaces: 1988-tomita-graph-structured-stack
short: "Masaru Tomita shows how several methods of analyzing sentences can follow competing readings without repeating the same work."
sources:
  - url: https://aclanthology.org/P88-1031/
    title: "Graph-structured Stack and Natural Language Parsing (ACL Anthology)"
    primary: true
  - url: https://aclanthology.org/P88-1031.pdf
    title: "Graph-structured Stack and Natural Language Parsing (full paper)"
---

## What happened
In June 1988, at the annual meeting of the Association for Computational Linguistics in Buffalo, New York, Masaru Tomita of Carnegie Mellon University described the graph-structured stack. A stack is the list where a parser, a program that works out a sentence's grammar, keeps its unfinished pieces. Tomita's version branches when several analyses are possible and merges branches that become identical. He had introduced it in his own earlier parsing method; this paper applied it to several others.

## Why it matters
In "I saw a man with a telescope", the telescope may belong to the man or to the viewer. Tomita wrote that existing parsers usually took exponential time in the worst case with such choices, while his device avoided duplicate work and ran in polynomial time, which grows far more slowly with sentence length.
