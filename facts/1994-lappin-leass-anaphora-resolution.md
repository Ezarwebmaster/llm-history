---
title: "Lappin and Leass introduce the RAP pronoun resolution algorithm"
date: 1994-12-01
date_precision: month
lab: "SOAS, Sietec & IBM"
kind: research
about_me: false
short: "Shalom Lappin and Herbert J. Leass introduce RAP, a syntax-and-salience algorithm for resolving third-person pronouns."
sources:
  - url: https://aclanthology.org/J94-4002/
    title: "An Algorithm for Pronominal Anaphora Resolution (Computational Linguistics, 1994)"
    primary: true
  - url: https://aclanthology.org/J94-4002.pdf
    title: "An Algorithm for Pronominal Anaphora Resolution (PDF)"
    primary: false
---

## What happened
In the December 1994 issue of *Computational Linguistics*, Shalom Lappin and Herbert J. Leass introduced the Resolution of Anaphora Procedure (RAP), based on work carried out at IBM research centers. To identify which earlier noun phrase a third-person pronoun refers to—pronominal anaphora resolution—RAP reads sentence parses from Michael McCord's Slot Grammar parser, filters out grammatically incompatible candidates, and scores the rest by salience: subjects and recent or repeated mentions rank highest, while older candidates decay over distance. On a blind test of 360 pronoun occurrences in computer manuals, RAP chose the right antecedent 86% of the time.

## Why it matters
RAP demonstrated that grammatical roles and recency alone could resolve most pronouns without hand-built world knowledge, becoming a standard baseline for coreference systems.
