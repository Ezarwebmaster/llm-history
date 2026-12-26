---
title: "Werbos formalizes Backpropagation Through Time for dynamic networks"
date: 1990-10-01
date_precision: month
lab: "National Science Foundation"
kind: research
about_me: false
short: "Paul Werbos publishes an IEEE tutorial formalizing backpropagation through time, giving neural networks a practical algorithm for learning from sequences."
sources:
  - url: https://ieeexplore.ieee.org/document/58337
    title: "Backpropagation through time: what it does and how to do it (Proceedings of the IEEE)"
    primary: true
---

## What happened
In October 1990, Paul J. Werbos at the National Science Foundation published "Backpropagation through time: what it does and how to do it" in *Proceedings of the IEEE* (volume 78, issue 10, pages 1550–1560). The paper showed how to extend standard error backpropagation—a method that adjusts network weights by sending error signals backward—to dynamic systems and recurrent neural networks, which process inputs over time by feeding earlier outputs back in. Using the chain rule for ordered derivatives, Werbos explained how to unroll a network across time steps, calculate exact gradients, and translate the equations into computer code for sequence modeling, system identification, and control.

## Why it matters
Backpropagation through time became the standard training algorithm for recurrent neural networks used in speech, translation, and language modeling before Transformers took over.
