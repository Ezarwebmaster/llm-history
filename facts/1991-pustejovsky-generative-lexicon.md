---
title: "The Generative Lexicon"
date: 1991-12-01
date_precision: month
lab: "Brandeis University"
kind: research
about_me: false
short: "James Pustejovsky proposes the Generative Lexicon, computing context-dependent word meanings dynamically instead of listing static dictionary senses."
sources:
  - url: https://aclanthology.org/J91-4003/
    title: "The Generative Lexicon (Computational Linguistics, Vol. 17, No. 4, ACL Anthology)"
    primary: true
  - url: https://aclanthology.org/J91-4003.pdf
    title: "The Generative Lexicon (PDF, pp. 409–441)"
    primary: false
---

## What happened
In the December 1991 issue of *Computational Linguistics* (pages 409–441), Brandeis University researcher James Pustejovsky argued that fixed, sense-enumerative dictionaries cannot capture logical polysemy—how one word systematically shifts meaning across contexts without splitting into unrelated homonyms. He modeled each lexical entry across four levels: argument structure (how predicates map to syntactic participants), event structure (states, processes, and transitions), qualia structure (four explanatory roles specifying an item's material parts, distinguishing form, intended purpose, and origin), and lexical inheritance (how words relate in a global type hierarchy). Compositional mechanisms such as type coercion (interpreting "John began a novel" via the novel's purpose or origin roles—reading or writing) and co-composition ("John baked the potato" versus "John baked the cake") derive contextual meanings dynamically.

## Why it matters
Replacing rigid sense catalogs with structured compositional operations gave computational semantics and lexicon engineering a concise framework for context-sensitive word meaning.
