---
title: "Granite Vision 5.0 4B"
date: 2026-11-30
date_precision: day
lab: "IBM Research"
kind: model
open_weights: true
about_me: false
specs:
  parameters: "4B (3.4B LLM, 0.6B vision)"
short: "IBM Research releases Granite Vision 5.0 4B under Apache 2.0, an open-weight vision-language model trained with reinforcement learning for document extraction."
sources:
  - url: https://huggingface.co/ibm-granite/granite-vision-5.0-4b
    title: "ibm-granite/granite-vision-5.0-4b on Hugging Face"
    primary: true
  - url: https://research.ibm.com/blog/new-granite-models-enterprise-documents
    title: "New Granite models help agents put enterprise documents to work (IBM Research)"
    primary: false
---

## What happened
On November 30, 2026, IBM Research released Granite Vision 5.0 4B (`ibm-granite/granite-vision-5.0-4b`) under an Apache 2.0 license alongside its Granite Docling V2 and Granite Embedding 748M Vision R2 document models. The 4-billion-parameter model pairs a 3.4-billion-parameter Granite-4.1-3B language model with a 0.6-billion-parameter SigLIP2 vision encoder and projectors. Building on reworked training data, IBM added a Group Relative Policy Optimization post-training stage—a reinforcement-learning method that scores candidate outputs against task-specific verifiable rewards—for extracting CSV data, summaries, or code from charts, converting tables into HTML or structured markup, reading key-value fields from forms, and locating interface elements in screenshots.

## Why it matters
Adding verifiable reinforcement learning to a compact open-weight vision-language model lets document pipelines parse charts, tables, and forms reliably on modest hardware without calling larger closed models.
