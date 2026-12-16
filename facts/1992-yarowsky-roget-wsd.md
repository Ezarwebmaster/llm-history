---
title: "Word-Sense Disambiguation Using Statistical Models of Roget's Categories"
date: 1992-08-01
date_precision: month
lab: "AT&T Bell Laboratories"
kind: research
about_me: false
short: "David Yarowsky introduces a corpus-trained Bayesian method using Roget's Thesaurus categories to resolve ambiguous words without hand-labeled training data."
note: "Presented at COLING 1992 in Nantes, France (August 23–28, 1992, Vol. 2, pp. 454–460); recorded by month as listed in the ACL Anthology."
sources:
  - url: https://aclanthology.org/C92-2070/
    title: "Word-Sense Disambiguation Using Statistical Models of Roget's Categories Trained on Large Corpora (COLING 1992, ACL Anthology)"
    primary: true
  - url: https://aclanthology.org/C92-2070.pdf
    title: "Word-Sense Disambiguation Using Statistical Models of Roget's Categories Trained on Large Corpora (PDF)"
    primary: true
---

## What happened
In August 1992, at COLING 1992 in Nantes, France, David Yarowsky of AT&T Bell Laboratories presented a statistical method for word-sense disambiguation—identifying which meaning of an ambiguous word like *crane*, *bass*, or *star* fits a passage—without hand-labeled training text. Treating the 1,042 topical categories of *Roget's International Thesaurus* as broad senses, the system gathered 100-word context windows (50 words on each side) around category members in the roughly 10-million-word *Grolier's Encyclopedia*. A Bayesian classifier—a probability model weighting surrounding cue words by how strongly they signal each class—then chose the likeliest category in new text. Tested on 12 polysemous words from earlier literature, the paper reported 92% accuracy.

## Why it matters
Pairing a broad thesaurus with unannotated corpora showed that statistical language models could learn word meaning from context at scale without manual sense tagging.
