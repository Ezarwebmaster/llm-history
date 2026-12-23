---
title: "Tomita details the graph-structured stack for natural language parsing"
date: 1988-06-01
date_precision: month
lab: "Carnegie Mellon University"
kind: research
about_me: false
short: "Masaru Tomita presents the graph-structured stack at ACL 1988 to parse ambiguous natural language grammars efficiently."
sources:
  - url: https://aclanthology.org/P88-1031/
    title: "Graph-structured Stack and Natural Language Parsing (ACL Anthology)"
    primary: true
---

## What happened
At the 26th Annual Meeting of the Association for Computational Linguistics in Buffalo, New York, in June 1988, Masaru Tomita of Carnegie Mellon University published "Graph-structured Stack and Natural Language Parsing" (pages 249–257). The paper details the graph-structured stack—a shared branching data structure that merges overlapping parsing paths—inside his generalized LR parser, an extension of left-to-right shift-reduce parsing for ambiguous grammars. Merging identical states lets the parser handle arbitrary non-cyclic context-free grammars and produce a shared-packed parse forest representing all valid sentence structures compactly.

## Why it matters
Natural language sentences often carry multiple valid grammatical readings, breaking deterministic parsers built for programming languages. Tomita's graph-structured stack offered a practical way to track ambiguity without repeating work, influencing later syntactic parsers and machine translation systems.
