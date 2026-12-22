---
title: "IBM researchers design a statistical decoder for continuous speech"
date: 1975-05-01
date_precision: month
lab: "IBM"
kind: research
about_me: false
short: "Jelinek, Bahl and Mercer describe a speech decoder that picks the most likely sentence using a statistical model of language."
sources:
  - url: https://api.crossref.org/works/10.1109/TIT.1975.1055384
    title: "Crossref record (May 1975)"
    primary: false
  - url: https://research.ibm.com/publications/design-of-a-linguistic-statistical-decoder-for-the-recognition-of-continuous-speech
    title: "IBM Research publication page and abstract"
    primary: true
---

## What happened
In May 1975, IBM's Frederick Jelinek, Lalit Bahl and Robert Mercer published a design for recognizing continuous speech in IEEE Transactions on Information Theory. It takes a string of speech sounds produced by an acoustic processor and picks the most likely sentence behind it. Its four parts are a statistical model of the language, a pronunciation dictionary with speaker-specific rules, a method for matching sound strings, and a word-by-word search.

## Why it matters
The authors set their approach, based on information theory, apart from the artificial intelligence methods then common. Using probabilities to judge which word sequences are likely is an ancestor of today's language models.
