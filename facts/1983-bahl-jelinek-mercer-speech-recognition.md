---
title: "Bahl, Jelinek, and Mercer formalize statistical speech recognition"
date: 1983-03-01
date_precision: month
lab: IBM Research
kind: research
about_me: false
short: "IBM researchers frame continuous speech recognition as maximum-likelihood decoding combining Markov language sources with probabilistic acoustic channels."
note: "Published in IEEE Transactions on Pattern Analysis and Machine Intelligence, Vol. PAMI-5, No. 2, pp. 179–190 (March 1983); some bibliographies list February 1983."
sources:
  - url: https://doi.org/10.1109/TPAMI.1983.4767370
    title: "A Maximum Likelihood Approach to Continuous Speech Recognition"
    primary: true
---

## What happened
In March 1983, Lalit R. Bahl, Frederick Jelinek, and Robert L. Mercer of IBM's Thomas J. Watson Research Center published "A Maximum Likelihood Approach to Continuous Speech Recognition" in *IEEE Transactions on Pattern Analysis and Machine Intelligence*. The paper framed recognizing spoken sentences as an information-theoretic decoding problem: find the word sequence with the highest combined probability given the recorded audio. It paired a Markov language source (a statistical model estimating word-sequence probabilities from recent context, such as trigrams) with a probabilistic acoustic channel modeled using hidden Markov models (state machines whose underlying states generate variable speech sounds). The authors also addressed estimating reliable parameters from sparse training data and outlined decoding methods suited to continuous speech.

## Why it matters
Unifying statistical language modeling, hidden Markov acoustic models, and maximum-likelihood decoding defined the dominant mathematical paradigm for speech recognition for decades.
