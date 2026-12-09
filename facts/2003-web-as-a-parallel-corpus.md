---
title: "The Web as a Parallel Corpus"
date: 2003-09-01
date_precision: month
lab: "University of Maryland & Johns Hopkins"
kind: research
about_me: false
short: "Philip Resnik and Noah Smith publish the STRAND system in Computational Linguistics, automatically mining bilingual parallel text from the Web."
sources:
  - url: https://aclanthology.org/J03-3002/
    title: "The Web as a Parallel Corpus (Computational Linguistics, 2003)"
    primary: true
  - url: https://doi.org/10.1162/089120103322711578
    title: "The Web as a Parallel Corpus (MIT Press DOI)"
    primary: false
---

## What happened
In the September 2003 issue of *Computational Linguistics* (pages 349–380), Philip Resnik of the University of Maryland and Noah A. Smith of Johns Hopkins University published "The Web as a Parallel Corpus." Building on Resnik's earlier prototype, they presented STRAND—a language-independent system that discovers bilingual parallel text (matching documents written in two languages that translate each other) across websites and the Internet Archive. STRAND pairs structural HTML matching and supervised classifiers over page layout with a content-based measure of translation equivalence using bilingual dictionaries, extending automated mining beyond European languages to pairs such as English–Chinese and English–Arabic.

## Why it matters
Statistical machine translation needed large parallel text collections that were scarce outside parliamentary records like the Canadian Hansard; STRAND showed how automated web mining could supply training bitexts at scale, laying groundwork for later web-crawled corpora.
