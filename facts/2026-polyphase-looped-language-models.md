---
title: "Polyphase Looped Language Models"
date: 2026-12-23
date_precision: day
lab: "Georgia Tech, Rutgers & collaborators"
kind: research
about_me: false
specs:
  parameters: "140M–1.3B"
short: "Researchers propose polyphase looped language models that compute multiple neighboring latent states in one forward pass to average predictions."
note: "arXiv:2612.39608 lists submission on December 23, 2026; some index listings show December 24, 2026."
sources:
  - url: https://arxiv.org/abs/2612.39608
    title: "Polyphase Looped Language Models (arXiv)"
    primary: true
---

## What happened
On December 23, 2026, Zekun Wang, Shijie Geng, Huiyuan Chen, Chuanneng Sun, Zekai Wang, and Yingqiang Ge (Georgia Tech, Rutgers, Case Western Reserve, and MIT) submitted "Polyphase Looped Language Models." Conventional looped language models repeatedly apply one layer block until an internal state converges to a single point estimate before decoding. To approximate a distribution of states without running costly separate loops, the authors parameterize a neighborhood around the converged state with a sinusoidal phase embedding (a wave-like positional signal), compute K neighboring states in parallel in one forward pass, and average their next-token distributions. Across 140M–1.3B parameters, they report lower validation loss, higher LAMBADA, CORE, ARC, HellaSwag, PIQA, and BBH scores, faster generation, and stronger GSM8K and MATH-500 scores (at 370M+) than the looped baseline Parcae.

## Why it matters
The paper suggests latent-space reasoning models can gain stability and accuracy by averaging neighboring states instead of committing to one vector.
