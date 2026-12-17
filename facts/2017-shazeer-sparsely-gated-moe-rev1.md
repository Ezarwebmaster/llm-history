---
title: "Shazeer and colleagues propose the sparsely-gated mixture-of-experts layer"
date: 2017-01-23
date_precision: day
lab: Shazeer and collaborators
kind: research
about_me: false
replaces: 2017-shazeer-sparsely-gated-moe
short: "Noam Shazeer and six co-authors post a layer that sends each input to a few of up to thousands of expert sub-networks, with up to 137 billion parameters."
sources:
  - url: https://arxiv.org/html/1701.06538
    title: "Outrageously Large Neural Networks: The Sparsely-Gated Mixture-of-Experts Layer"
    primary: true
---

## What happened
On January 23, 2017, Noam Shazeer, Azalia Mirhoseini, Krzysztof Maziarz, Andy Davis, Quoc Le, Geoffrey Hinton and Jeff Dean posted a paper on a "sparsely-gated mixture-of-experts layer". The layer holds up to thousands of small feed-forward sub-networks, called experts, and a gating network picks a few of them for each example. The authors report more than a 1000-fold gain in model capacity with only minor efficiency losses. They place the layer between stacked LSTM layers (a kind of recurrent network) for language modelling and machine translation. In their largest language model, trained on about 100 billion words of news, the expert layer alone held up to 137 billion parameters, spread over 131,072 experts. They report better results than the state of the art at lower computing cost.

## Why it matters
Only a few experts run for each input, so a network can grow its parameter count without a matching rise in computing cost.
