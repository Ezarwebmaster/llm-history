---
title: "Floyd proves ambiguity in phrase-structure grammars is undecidable"
date: 1962-10-01
date_precision: month
lab: "Computer Associates"
kind: research
about_me: false
short: "Robert W. Floyd proves in Communications of the ACM that no general algorithm can decide whether a phrase-structure grammar is ambiguous."
sources:
  - url: https://dl.acm.org/doi/10.1145/368959.368993
    title: "On ambiguity in phrase structure languages (Communications of the ACM, October 1962)"
    primary: true
  - url: https://en.wikipedia.org/wiki/Ambiguous_grammar
    title: "Ambiguous grammar (Wikipedia)"
    primary: false
---

## What happened
In the October 1962 issue of *Communications of the ACM*, Robert W. Floyd published "On ambiguity in phrase structure languages," a short paper showing that the ambiguity problem for phrase-structure grammars—now called context-free grammars, which define valid sentences through recursive rewrite rules—is undecidable. A grammar is ambiguous if at least one string can be derived in more than one valid way, producing different parse trees. Floyd demonstrated that no general algorithm can inspect an arbitrary grammar and determine whether such ambiguity exists.

## Why it matters
Because phrase-structure grammars underpinned early work on both natural-language parsing and programming languages, Floyd's proof established a fundamental theoretical limit on rule-based language analysis, showing why automatic parsers cannot verify ambiguity for general grammars.
