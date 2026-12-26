---
title: "Aho introduces indexed grammars to extend context-free syntax"
date: 1967-10-18
date_precision: day
lab: "Princeton University"
kind: research
about_me: false
short: "Alfred V. Aho presents indexed grammars, extending context-free grammars with symbol stacks to capture deeper syntactic dependencies."
note: "Presented at the IEEE 8th Annual Symposium on Switching and Automata Theory in Austin on October 18–20, 1967 from Aho's Princeton University Ph.D. research (supported by Bell Telephone Laboratories); an expanded version appeared in the Journal of the ACM in October 1968."
sources:
  - url: https://doi.org/10.1109/FOCS.1967.16
    title: "Indexed Grammars — An Extension of Context Free Grammars (IEEE SWAT 1967)"
    primary: true
  - url: https://doi.org/10.1145/321479.321488
    title: "Indexed Grammars—An Extension of Context-Free Grammars (Journal of the ACM, 1968)"
    primary: false
---

## What happened
At the IEEE Eighth Annual Symposium on Switching and Automata Theory in Austin, Texas (October 18–20, 1967), Alfred V. Aho of Princeton University presented "Indexed Grammars—An Extension of Context Free Grammars," publishing an expanded version in the *Journal of the ACM* in October 1968. Standard context-free grammars—rewriting rules that expand each phrase symbol independently of surrounding words—cannot enforce matching counts across three or more separate parts of a string. Aho attached stacks of index flags to phrase symbols so derivations can push, pop, and copy constraints down branches. He showed that indexed languages strictly contain context-free languages while remaining a proper subset of context-sensitive languages, retaining decidable membership and corresponding to nested-stack automata (abstract machines that manipulate stacks within stacks).

## Why it matters
Indexed grammars established a tractable middle ground above context-free syntax, later adapted in computational linguistics to parse cross-serial and long-distance dependencies.
