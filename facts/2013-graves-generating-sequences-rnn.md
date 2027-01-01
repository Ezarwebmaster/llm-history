---
title: "Graves shows LSTM networks can generate text and handwriting"
date: 2013-08-04
date_precision: day
lab: University of Toronto
kind: research
about_me: false
short: "Alex Graves posts a paper showing LSTM networks can predict text one character at a time and synthesize handwriting."
note: "The arXiv abstract page gives no affiliation; the paper's HTML version (v5) lists the University of Toronto."
sources:
  - url: https://arxiv.org/abs/1308.0850
    title: "Generating Sequences With Recurrent Neural Networks (arXiv)"
    primary: true
  - url: https://arxiv.org/html/1308.0850v5
    title: "Generating Sequences With Recurrent Neural Networks (HTML version)"
    primary: false
---

## What happened
Alex Graves posted this paper to arXiv on 4 August 2013. It shows that LSTM networks, a kind of recurrent neural network built to remember information over long stretches, can generate sequences by predicting one step at a time. For text, he trained on the Penn Treebank and on Hutter Prize Wikipedia data; the Wikipedia network had seven layers of 700 LSTM cells. He then extended the method to online handwriting and to handwriting synthesis conditioned on a text sequence.

## Why it matters
The paper is an early demonstration of a neural network writing long, structured text one character at a time, the same next-step prediction that later language models use at much larger scale.
