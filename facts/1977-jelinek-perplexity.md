---
title: "IBM researchers propose perplexity as a measure of speech task difficulty"
date: 1977-12-01
date_precision: month
lab: "IBM"
kind: research
about_me: false
short: "Jelinek, Mercer, Bahl and Baker argue that perplexity measures how hard a speech recognition task is better than vocabulary size does."
sources:
  - url: https://doi.org/10.1121/1.2016299
    title: "Perplexity—a measure of the difficulty of speech recognition tasks (JASA 62, S63)"
    primary: true
  - url: https://api.crossref.org/works/10.1121/1.2016299
    title: "Crossref record: December 1977, authors at IBM Thomas J. Watson Research Center"
  - url: https://en.wikipedia.org/wiki/Perplexity
    title: "Perplexity (Wikipedia)"
---

## What happened
In a one-page abstract in the December 1977 supplement of the *Journal of the Acoustical Society of America*, F. Jelinek, R. L. Mercer, L. R. Bahl and J. K. Baker of IBM asked how to say that one speech recognition task is harder than another. Counting the words in the vocabulary, they argued, is not enough. They proposed perplexity: roughly, how many equally likely words the system must choose between at each step. One IBM task had a vocabulary of 1,000 words but a perplexity of only about 21. The authors noted that the measure had weaknesses too.

## Why it matters
Perplexity became a common way to score language models: the lower it is, the less the model is surprised by real text.
