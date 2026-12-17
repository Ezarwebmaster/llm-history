---
title: "Melis, Dyer and Blunsom find well-tuned LSTMs beat newer language models"
date: 2017-07-18
date_precision: day
lab: DeepMind
kind: research
about_me: false
short: "A DeepMind study re-tunes several neural language models on equal terms and finds that properly regularised standard LSTMs beat newer designs."
sources:
  - url: https://arxiv.org/abs/1707.05589v1
    title: "On the State of the Art of Evaluation in Neural Language Models"
    primary: true
---

## What happened
On July 18, 2017, Gábor Melis, Chris Dyer and Phil Blunsom of DeepMind (Blunsom also at the University of Oxford) posted a paper that re-tested several recurrent neural network language models. They noted that earlier results came from different code bases and limited computing budgets. So they let an automatic search tune each model's settings (its hyperparameters) on a large scale. They concluded that standard LSTMs, a long-established kind of recurrent network, outperformed more recent designs such as Recurrent Highway Networks once properly regularised, that is, kept from memorising their training text. They reported a new state of the art on the Penn Treebank and Wikitext-2 datasets.

## Why it matters
The paper showed that claimed gains in language modelling can come from tuning effort rather than from a better design. Comparing models fairly means giving each one the same chance to be tuned.
