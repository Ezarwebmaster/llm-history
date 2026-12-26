---
title: "McDonald and Pereira introduce second-order dependency parsing"
date: 2006-04-01
date_precision: month
lab: "University of Pennsylvania"
kind: research
about_me: false
short: "Ryan McDonald and Fernando Pereira extend graph-based dependency parsing to second-order features and non-projective trees at EACL 2006."
sources:
  - url: https://aclanthology.org/E06-1011/
    title: "Online Learning of Approximate Dependency Parsing Algorithms (ACL Anthology)"
    primary: true
---

## What happened
In April 2006 at EACL 2006 in Trento, Italy, Ryan McDonald and Fernando Pereira of the University of Pennsylvania presented "Online Learning of Approximate Dependency Parsing Algorithms." Earlier graph-based dependency parsers scored each word-to-word link independently; McDonald and Pereira extended scoring to second-order features capturing adjacent sibling words sharing a grammatical head. Because exact search over crossing (non-projective) dependency links with second-order features is computationally intractable, they combined exact projective parsing with approximate edge-rearrangement search, trained online via MIRA (Margin Infused Relaxed Algorithm, a large-margin weight-update method). The parser reached 91.5% unlabeled attachment accuracy on English Penn Treebank sentences and 85.2% on Czech in the Prague Dependency Treebank.

## Why it matters
Second-order graph-based parsing with online margin learning established a high-accuracy template for multilingual syntactic analysis across free-word-order languages.
