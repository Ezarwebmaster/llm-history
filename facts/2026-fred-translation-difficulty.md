---
title: "FRED measures how much help a translation test gives a model"
date: 2026-03-26
date_precision: day
lab: "Chen and collaborators"
kind: research
about_me: false
short: "Danlu Chen and colleagues propose four measures to help compare translation scores for languages with little training material."
sources:
  - url: https://arxiv.org/abs/2603.25222
    title: "Translation or Recitation? Calibrating Evaluation Scores for Machine Translation of Extremely Low-Resource Languages"
    primary: true
---

## What happened
Danlu Chen and colleagues posted a paper asking why translation scores vary so much across languages with little written material available for training. Their four measures, called FRED, examine how finely a model splits words into pieces, how closely test examples resemble training examples, how much of the language the model encountered in earlier training and how varied the texts are.

## Why it matters
A model translating a sentence much like one it has seen before has a head start. The authors found that overlap between training and test material and prior exposure to a language explained much of the variation in scores. Reporting those measures alongside a score helps readers judge how hard the test was.
