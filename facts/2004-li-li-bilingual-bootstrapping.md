---
title: "Li and Li use bilingual bootstrapping to disambiguate word translations"
date: 2004-03-01
date_precision: month
lab: "Microsoft Research Asia"
kind: research
about_me: false
short: "Hang Li and Cong Li propose bilingual bootstrapping, which learns word translation choices from unlabelled text in two languages at once."
sources:
  - url: https://aclanthology.org/J04-1001/
    title: "Word Translation Disambiguation Using Bilingual Bootstrapping"
    primary: true
  - url: https://aclanthology.org/J04-1001.pdf
    title: "Word Translation Disambiguation Using Bilingual Bootstrapping (full paper)"
  - url: https://aclanthology.org/volumes/J04-1/
    title: "Computational Linguistics, Volume 30, Number 1, March 2004"
---

## What happened
In March 2004, Hang Li and Cong Li of Microsoft Research Asia published "Word Translation Disambiguation Using Bilingual Bootstrapping" in *Computational Linguistics*. Choosing the right translation of an ambiguous word, such as English "plant" meaning factory or flora, can be treated as a classification problem. Earlier bootstrapping methods worked in one language only, starting from a few labelled sentences. The authors train classifiers in the source and target languages in parallel, labelling unlabelled text and exchanging what they learn between the two. Their experiments show it consistently and significantly outperforms monolingual bootstrapping.

## Why it matters
Translation systems can learn word choices from large amounts of unlabelled text, which reduces the need for costly human labelling.
