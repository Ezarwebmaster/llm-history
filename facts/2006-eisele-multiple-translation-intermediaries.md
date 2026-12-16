---
title: "Eisele proposes machine translation through several languages"
date: 2006-05-01
date_precision: month
lab: Saarland University
kind: research
about_me: false
short: "Andreas Eisele proposes combining translations through several intermediate languages when little direct training text exists."
sources:
  - url: https://aclanthology.org/L06-1398/
    title: "Parallel Corpora and Phrase-Based Statistical Machine Translation for New Language Pairs via Multiple Intermediaries"
    primary: true
  - url: https://aclanthology.org/L06-1398.pdf
    title: "Full paper, LREC 2006"
---

## What happened
At LREC in May 2006, Andreas Eisele described using United Nations translations to build tables of likely phrase matches. In preliminary tests, those tables helped translate Russian into English, French and Spanish. He proposed using all three languages to supply candidate phrases for a further translation into a language such as German. The paper reported initial tests of the component systems and left the full translation chain for future work.

## Why it matters
Training a translation system directly takes many examples of the same sentences in both languages. Combining routes through several languages offered a way to reuse collections of translated text when examples were scarce for the pair people wanted to translate.
