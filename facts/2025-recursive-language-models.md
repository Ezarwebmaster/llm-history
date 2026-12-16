---
title: "Recursive Language Models"
date: 2025-12-31
date_precision: day
lab: Zhang, Kraska and Khattab
kind: research
about_me: false
short: "A model can write code to inspect a long document and ask copies of itself to work on selected passages."
sources:
  - url: https://arxiv.org/abs/2512.24601v1
    title: "Recursive Language Models, first submission"
    primary: true
---

## What happened
On December 31, 2025, Alex L. Zhang, Tim Kraska and Omar Khattab submitted a paper describing how to keep a long input outside the text a language model sees at once. The model writes code to find and split up passages. It can call itself again on a passage, and that call can divide the work further.

## Why it matters
The amount of text a model can see in one call sets a limit on how much it can read at once. The authors reported handling inputs up to 100 times that size by letting the model decide which parts to read in separate calls.
