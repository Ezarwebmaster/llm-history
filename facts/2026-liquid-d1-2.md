---
title: "Liquid AI d1.2"
date: 2026-11-16
date_precision: day
lab: "Liquid AI"
kind: model
open_weights: false
about_me: false
short: "Liquid AI releases d1.2, an omnimodal decision model that reads text, images and audio to output calibrated probabilities rather than generated text."
specs:
  context: "65,536 tokens"
sources:
  - url: https://www.liquid.ai/blog/d1-2
    title: "d1.2: State-of-the-Art Omnimodal Decision Models"
    primary: true
---

## What happened
On November 16, 2026, Liquid AI released d1.2 alongside a larger d1.2-ultra variant through its hosted API, replacing its earlier d1, d1.1, and d1-ultra models. Unlike conversational language models that generate text token by token, d1.2 is an omnimodal decision model: it processes text, images, and audio together across a 65,536-token context window and returns calibrated probability scores and structured outputs without generating reply tokens. Compared with earlier versions, it adds native audio understanding and typed output formats including exact value extraction, character spans, numeric ranges, and image bounding boxes.

## Why it matters
Classification, routing, and data extraction do not require free-form text generation; a model built solely to score outcomes and extract structured fields avoids output-token overhead and returns calibrated confidence directly.
