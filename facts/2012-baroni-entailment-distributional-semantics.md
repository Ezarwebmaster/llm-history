---
title: "Baroni and colleagues test phrasal entailment in distributional semantics"
date: 2012-04-01
date_precision: month
lab: "University of Trento & collaborators"
kind: research
about_me: false
short: "Baroni and colleagues show at EACL 2012 that classifiers over distributional semantic word and phrase vectors can infer logical entailment above the word level."
sources:
  - url: https://aclanthology.org/E12-1004/
    title: "Entailment above the word level in distributional semantics (ACL Anthology)"
    primary: true
---

## What happened
In April 2012 at EACL 2012 in Avignon, France (pp. 23–32), Marco Baroni, Raffaella Bernardi (University of Trento), Ngoc-Quynh Do (Free University of Bozen-Bolzano), and Chung-chieh Shan (Cornell University and University of Tsukuba) published "Entailment above the word level in distributional semantics." Distributional semantics represents word meanings as numeric vectors learned from surrounding text, capturing lexical similarity well while leaving logical inference over phrases largely to symbolic formal semantics. The authors trained classifiers on pairs of distributional vectors for words and composed phrases. Entailment learned from adjective-noun phrases to head nouns ("big cat" entails "cat") generalized to lexical noun pairs ("dog" entails "animal"), and quantifier-phrase entailment ("many dogs" entails "some dogs") generalized to unseen quantifiers ("all cats" entails "several cats"), with distinct cues for nominal versus quantifier constructions.

## Why it matters
The study helped bridge empirical vector-space word representations and logical inference over multi-word phrases, an early step toward compositional semantic reasoning.
