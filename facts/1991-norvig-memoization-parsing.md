---
title: "Norvig shows memoization turns a simple parser into Earley's"
date: 1991-03-01
date_precision: month
lab: "University of California, Berkeley"
kind: research
about_me: false
short: "Peter Norvig shows that a simple top-down parser, once it remembers past results, matches the cost of Earley's parsing algorithm."
sources:
  - url: https://aclanthology.org/J91-1004/
    title: "Techniques for Automatic Memoization with Applications to Context-Free Parsing (ACL Anthology)"
    primary: true
---

## What happened
In the March 1991 issue of *Computational Linguistics* (Volume 17, Number 1, pp. 91–98), Peter Norvig of the University of California, Berkeley, showed that a simple top-down parser that backtracks, meaning it tries one analysis and returns to try another when it fails, can behave like Earley's algorithm. The trick is memoization: the program stores each result it computes and reuses it instead of repeating the work. Norvig reports that the memoized parser has the same complexity as Earley's algorithm but parses parts of a sentence in a different order. The paper gives a full Common Lisp implementation and sketches the idea for other languages.

## Why it matters
It gave students of language processing a short, concrete way to see how efficient parsing relates to a simple recursive program.
