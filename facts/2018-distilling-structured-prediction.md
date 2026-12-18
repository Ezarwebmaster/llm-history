---
title: "Distilling several models into one for language tasks"
date: 2018-07-01
date_precision: month
lab: Liu and collaborators
kind: research
about_me: false
short: "Liu and colleagues report a way to train one model from several for parsing and translation."
sources:
  - url: https://aclanthology.org/P18-1129/
    title: "Distilling Knowledge for Search-based Structured Prediction"
    primary: true
---

## What happened
Yijia Liu and colleagues trained a single model to learn from a group of models with different initializations. Their experiments included machine translation and dependency parsing, which identifies relationships between words in a sentence.

## Why it matters
The work explores how a single model can learn from the combined predictions of several models, improving its performance on the tasks studied.
