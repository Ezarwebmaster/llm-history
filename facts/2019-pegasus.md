---
title: "PEGASUS learns summarization by reconstructing missing sentences"
date: 2019-12-18
date_precision: day
lab: Zhang and collaborators
kind: research
about_me: false
short: "PEGASUS prepares a model for summarization by asking it to reconstruct important sentences removed from documents."
sources:
  - url: https://arxiv.org/abs/1912.08777
    title: "PEGASUS: Pre-training with Extracted Gap-sentences for Abstractive Summarization"
    primary: true
---

## What happened
Jingqing Zhang and colleagues proposed training on documents with important sentences removed. The model generates those sentences together from the remaining text, preparing it to write summaries.

## Why it matters
The training exercise resembles the eventual summarization task. It explores how unlabeled documents can prepare a model for writing short accounts of longer texts.
