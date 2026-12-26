---
title: "Amari analyzes stochastic descent for adaptive pattern classifiers"
date: 1967-06-01
date_precision: month
lab: "Kyushu University"
kind: research
about_me: false
short: "Shun-ichi Amari publishes a probabilistic-descent theory proving convergence and speed-accuracy tradeoffs for adaptive pattern classifiers on overlapping data."
sources:
  - url: https://doi.org/10.1109/PGEC.1967.264666
    title: "A Theory of Adaptive Pattern Classifiers (IEEE Transactions on Electronic Computers, Vol. EC-16, No. 3)"
    primary: true
---

## What happened
In June 1967, Shun-ichi Amari of Kyushu University published "A Theory of Adaptive Pattern Classifiers" in *IEEE Transactions on Electronic Computers* (Vol. EC-16, No. 3, pp. 299–307). Studying error-correction learning rules for threshold logic and perceptron-like classifiers—early single-layer neural models that adjust numerical weights after each training example—Amari analyzed learning through a probabilistic (stochastic) gradient-descent framework, updating weights along noisy single-sample estimates of the error slope. He proved that even when pattern classes overlap and cannot be separated cleanly by a line, the weights still converge close to a minimum-risk decision boundary, and he quantified the tradeoff between learning speed and final accuracy across general and piecewise-linear discriminant functions.

## Why it matters
Establishing rigorous convergence theory for stochastic-descent learning on non-separable data helped lay the mathematical foundation for modern neural network optimization.
