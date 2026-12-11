---
title: "PARSEVAL Grammar Evaluation Procedure"
date: 1991-02-01
date_precision: month
lab: "IBM, UPenn & collaborators"
kind: research
about_me: false
short: "Ezra Black, Mitchell Marcus, and collaborators introduce a bracket-based procedure for quantitatively comparing English syntactic parsers across grammars."
sources:
  - url: https://aclanthology.org/H91-1060/
    title: "A Procedure for Quantitatively Comparing the Syntactic Coverage of English Grammars (DARPA 1991)"
    primary: true
  - url: https://aclanthology.org/H91-1/
    title: "Proceedings of the Workshop on Speech and Natural Language (Pacific Grove, February 19–22, 1991)"
    primary: false
note: "The ACL Anthology lists February 19–22, 1991 for the DARPA Speech and Natural Language Workshop in Pacific Grove, California, so the event is dated by month."
---

## What happened
At the February 19–22, 1991 DARPA Speech and Natural Language Workshop in Pacific Grove, California, fifteen researchers from IBM, Bellcore, AT&T Bell Laboratories, BBN, NYU, the University of Pennsylvania, and other sites presented a shared method to score English syntactic parsers (programs that map a sentence's grammatical tree). Because rival grammar frameworks used incompatible phrase labels, the authors removed disputed elements—such as auxiliary verbs, null categories, and punctuation—and compared unlabeled constituent boundaries (nested word groupings) against hand-parsed reference trees from the Penn Treebank. They measured recall (the share of reference groupings recovered) and crossing brackets (groupings that partially overlap a reference span instead of nesting cleanly).

## Why it matters
Later called the PARSEVAL procedure, bracket-based scoring gave computational linguistics a standard way to compare rule-based and statistical parsers on shared text collections.
