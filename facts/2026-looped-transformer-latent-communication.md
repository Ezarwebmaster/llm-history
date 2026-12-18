---
title: "Looped Transformers exchange internal states as communication"
date: 2026-12-10
date_precision: day
lab: Jiaheng Chen
kind: research
about_me: false
short: "Jiaheng Chen reports that looped Transformers can exchange internal representations without generating text."
sources:
  - url: https://arxiv.org/abs/2612.16395
    title: "Thinking is Talking: Looped Transformers Natively Support Latent Communication"
    primary: true
---

## What happened
Jiaheng Chen studied whether looped Transformers can pass internal representations between model instances without extra training or producing natural-language messages. Experiments found accuracy comparable to communication through full text on the studied tasks, with broad compatibility across different loop depths.

## Why it matters
The work suggests recurrent models may coordinate through internal states, which could reduce generated tokens in multi-model reasoning.
