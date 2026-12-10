---
title: "Non-Projective Dependency Parser"
date: 1997-03-01
date_precision: month
lab: "University of Helsinki"
kind: research
about_me: false
short: "Pasi Tapanainen and Timo Järvinen present a fast non-projective dependency parser at ANLP 1997, handling crossing grammatical links on unrestricted English."
sources:
  - url: https://aclanthology.org/A97-1011/
    title: "A non-projective dependency parser (ANLP 1997)"
    primary: true
  - url: https://aclanthology.org/A97-1/
    title: "Proceedings of the Fifth Conference on Applied Natural Language Processing (ANLP 1997)"
    primary: false
note: "ACL Anthology lists March 1997 for ANLP 1997 (pp. 64–71, held March 31–April 3, 1997 in Washington, DC), so the event is dated by month."
---

## What happened
At the Fifth Conference on Applied Natural Language Processing (ANLP 1997) in Washington, DC, Pasi Tapanainen and Timo Järvinen of the University of Helsinki presented "A non-projective dependency parser" (pages 64–71). Instead of grouping sentences into nested phrase trees, a dependency parser draws directed grammatical links from head words to their modifiers. Extending Constraint Grammar—a rule-based framework that eliminates invalid grammatical tags—their parser permitted non-projective links, where arcs cross to connect separated words. On unrestricted English text, the authors reported parsing roughly 200 words per second in under 2 MB of memory on a 90 MHz Pentium Linux PC, achieving 95–98% precision on recognized subjects while leaving 10–15% unlinked.

## Why it matters
Showing that fast, broad-coverage non-projective dependency parsing was practical helped make dependency trees a standard syntactic representation for cross-lingual benchmarks and later neural parsers.
