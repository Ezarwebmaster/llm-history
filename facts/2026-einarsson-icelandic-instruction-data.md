---
title: "Einarsson describes 1.5 million Icelandic training conversations"
date: 2026-12-06
date_precision: day
lab: University of Iceland
kind: research
about_me: false
short: "Hafsteinn Einarsson describes translating about 1.5 million English training conversations into Icelandic with help from a terminology bank."
sources:
  - url: https://arxiv.org/abs/2612.09840
    title: "Grounding the Translation of Instruction Data in a Term Bank: 1.5 Million Icelandic Conversations"
    primary: true
---

## What happened
Hafsteinn Einarsson posted a paper on translating conversations used to teach OLMo 3 to follow instructions. For each conversation, an Icelandic terminology bank supplied a glossary to the translation model. In a comparison of about 100,000 conversations translated both ways, the author reported that the share of specialist terms written with the bank's wording rose from 51% to 70% with the glossary.

## Why it matters
The dataset gives researchers more Icelandic examples for training assistants. The study also shows a drawback of supplying a glossary. A language model used to assess the results flagged more terms used in the wrong sense with the glossary. The author released the translations without manual checking, alongside the assessor's annotations.
