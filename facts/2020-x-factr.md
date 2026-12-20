---
title: "X-FACTR tests factual recall across languages"
date: 2020-11-01
date_precision: month
lab: Jiang and collaborators
kind: research
about_me: false
short: "X-FACTR asks language models to fill in missing facts across languages, including answers that span several words."
sources:
  - url: https://aclanthology.org/2020.emnlp-main.479/
    title: "X-FACTR: Multilingual Factual Knowledge Retrieval from Pretrained Language Models"
    primary: true
---

## What happened
The EMNLP proceedings published a paper by Zhengbao Jiang and colleagues describing X-FACTR. The researchers gave models sentences with a blank where a name or other fact belonged. They tested several ways to generate answers that take more than one piece of text to spell out.

## Why it matters
A test that accepts only one word can rule out a correct place name before the model even tries. Allowing longer answers let the researchers explore how well models could recall facts across languages with different amounts of available data.
