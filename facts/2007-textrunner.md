---
title: "TextRunner for Open Information Extraction"
date: 2007-04-01
date_precision: month
lab: "University of Washington"
kind: research
about_me: false
short: "University of Washington researchers present TextRunner, a scalable Open Information Extraction system extracting relational tuples from raw web text."
sources:
  - url: https://aclanthology.org/N07-4013/
    title: "TextRunner: Open Information Extraction on the Web (ACL Anthology)"
    primary: true
  - url: https://aclanthology.org/N07-4013.pdf
    title: "TextRunner: Open Information Extraction on the Web (PDF)"
    primary: true
note: "Presented at NAACL-HLT 2007 in Rochester, New York (April 2007, pp. 25–26); ACL Anthology dates the proceedings to April 2007 without a single presentation day."
---

## What happened
In April 2007, at the NAACL-HLT demonstration program in Rochester, New York, Alexander Yates, Michele Banko, Matthew Broadhead, Michael Cafarella, Oren Etzioni, and Stephen Soderland at the University of Washington presented TextRunner, an operational system for Open Information Extraction—an approach that reads raw text in a single pass to extract subject-relation-object tuples without pre-defined relation lists or hand-labeled training examples for each relation. Instead of relying on domain-specific extraction rules, TextRunner parses sentences, identifies candidate relational tuples autonomously, assigns probability scores to extracted assertions, and indexes them for fast querying across web-scale text collections.

## Why it matters
Decoupling relation extraction from fixed schemas and manual rule writing allowed systems to harvest millions of open-domain assertions directly from the web, laying practical foundations for large-scale knowledge bases and unsupervised machine reading.
