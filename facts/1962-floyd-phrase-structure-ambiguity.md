---
title: "Floyd proves ambiguity in phrase-structure grammars is undecidable"
date: 1962-10-01
date_precision: month
lab: "Computer Associates"
kind: research
about_me: false
short: "Robert W. Floyd shows that no general algorithm can decide whether an arbitrary phrase-structure (context-free) grammar is structurally ambiguous."
note: "Published in Communications of the ACM (Vol. 5, No. 10, October 1962, p. 526); David G. Cantor independently published an equivalent undecidability proof for Backus systems the same month in Journal of the ACM."
sources:
  - url: https://dl.acm.org/doi/10.1145/368959.368993
    title: "On Ambiguity in Phrase Structure Languages (Communications of the ACM, Vol. 5, No. 10)"
    primary: true
---

## What happened
In October 1962, Robert W. Floyd of Computer Associates published "On Ambiguity in Phrase Structure Languages" in *Communications of the ACM* (Vol. 5, No. 10, p. 526). Studying phrase-structure grammars—now called context-free grammars, which define valid sentences through recursive rewrite rules—Floyd addressed whether a computer can automatically check if an arbitrary grammar is ambiguous (able to produce at least one string with two or more distinct parse trees). By reducing Emil Post's correspondence problem (a known unsolvable string-matching puzzle) to grammar ambiguity, he showed that no general algorithm can decide the question for every grammar, matching David G. Cantor's independent proof published the same month.

## Why it matters
Proving that syntactic ambiguity cannot be automatically ruled out in general shaped how early computational linguistics and compiler research designed constrained, parseable grammars.
