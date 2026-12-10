---
title: "Distant Supervision for Relation Extraction"
date: 2009-08-01
date_precision: month
lab: "Stanford University"
kind: research
about_me: false
short: "Stanford researchers introduce distant supervision at ACL-IJCNLP 2009, aligning Freebase with Wikipedia to train relation extractors without labeled data."
sources:
  - url: https://aclanthology.org/P09-1113/
    title: "Distant supervision for relation extraction without labeled data (ACL-IJCNLP 2009)"
    primary: true
  - url: https://aclanthology.org/P09-1/
    title: "Proceedings of the Joint Conference of the 47th Annual Meeting of the ACL and the 4th IJCNLP of the AFNLP"
    primary: false
note: "ACL Anthology lists August 2009 for ACL-IJCNLP 2009 Volume 1 (pp. 1003–1011) in Suntec, Singapore, so the event is dated by month."
---

## What happened
In August 2009, at ACL-IJCNLP 2009 in Suntec, Singapore, Mike Mintz, Steven Bills, Rion Snow, and Daniel Jurafsky of Stanford University presented "Distant supervision for relation extraction without labeled data" (pages 1003–1011). Relation extraction—identifying structured facts in text, such as who founded a company—previously relied on small hand-labeled datasets. Instead, the authors paired Freebase, a structured database of facts, with unlabeled Wikipedia articles: whenever two entities shared a Freebase relation, sentences mentioning both were gathered as noisy training examples for a classifier using word, part-of-speech, and syntax features (grammatical links between words). Using 1.8 million Freebase instances across 102 relations and 940,000 entities, their model extracted 10,000 new relation instances at 67.6% human-judged precision.

## Why it matters
Distant supervision showed how structured databases could turn raw web text into million-scale training sets, shaping large-scale corpus construction before modern pretraining.
