---
title: "Klein and Simmons's Computational Grammar Coder"
date: 1963-07-01
date_precision: month
lab: "System Development Corporation"
kind: research
about_me: false
short: "Sheldon Klein and Robert F. Simmons publish an early automatic English part-of-speech tagger that classifies words using suffixes and context."
sources:
  - url: https://doi.org/10.1145/321172.321180
    title: "A Computational Approach to Grammatical Coding of English Words (Journal of the ACM, July 1963)"
    primary: true
  - url: https://dl.acm.org/doi/10.1145/321172.321180
    title: "A Computational Approach to Grammatical Coding of English Words — ACM Digital Library"
    primary: false
---

## What happened
In the July 1963 issue of the *Journal of the ACM* (Vol. 10, No. 3, pp. 334–347), Sheldon Klein and Robert F. Simmons of the System Development Corporation described a Computational Grammar Coder—an operational program on the IBM 7090 that labeled English words by part of speech. Rather than looking up every word in a huge dictionary, the program fit inside 15,000 computer words and combined a small list of common function and irregular words with suffix rules and local context frames, the grammatical patterns formed by neighboring words. Running at more than 1,250 words per minute, it correctly and unambiguously coded over 90 percent of words in two samples of scientific writing.

## Why it matters
Klein and Simmons showed that word endings and surrounding context could classify unseen words in unrestricted text, establishing a template for automatic part-of-speech tagging.
