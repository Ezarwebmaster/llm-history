---
title: "Forney generalizes the Viterbi algorithm for Markov sequence decoding"
date: 1973-03-01
date_precision: month
lab: "Codex Corporation"
kind: research
about_me: false
short: "G. David Forney Jr. frames the Viterbi algorithm as general finite-state Markov sequence estimation and applies it to contextual English text recognition."
sources:
  - url: https://doi.org/10.1109/PROC.1973.9030
    title: "The Viterbi Algorithm (Proceedings of the IEEE, Vol. 61, No. 3)"
    primary: true
  - url: https://www2.isye.gatech.edu/~yxie77/ece587/viterbi_algorithm.pdf
    title: "The Viterbi Algorithm — G. David Forney, Jr. (March 1973 PDF)"
    primary: false
---

## What happened
In March 1973, G. David Forney, Jr. of Codex Corporation published "The Viterbi Algorithm" in *Proceedings of the IEEE* (Vol. 61, No. 3, pp. 268–278). Generalizing Andrew Viterbi's 1967 error-correcting code decoder, Forney formulated a recursive shortest-path search through a state-over-time trellis diagram to recover the most probable state sequence of any discrete-time finite-state Markov process (a step-by-step statistical model whose next state depends only on the current state) observed in memoryless noise. To show its reach beyond communications, Forney modeled English text as a Markov chain over 27 letter-and-space symbols weighted by character n-gram frequencies, applying the algorithm to resolve ambiguous optical character recognition outputs using linguistic context.

## Why it matters
Casting noisy sequence decoding as linear-time trellis search made Viterbi decoding the standard inference method for hidden Markov models across speech recognition, part-of-speech tagging, and word alignment.
