---
title: "Baum and colleagues publish iterative estimation for hidden Markov models"
date: 1970-02-01
date_precision: month
lab: "IDA, Caltech & Columbia"
kind: research
about_me: false
short: "Leonard Baum, Ted Petrie, George Soules, and Norman Weiss publish an iterative method to fit hidden-state Markov models to observed sequences."
sources:
  - url: https://doi.org/10.1214/aoms/1177697196
    title: "A Maximization Technique Occurring in the Statistical Analysis of Probabilistic Functions of Markov Chains (Annals of Mathematical Statistics, Feb. 1970)"
    primary: true
  - url: https://projecteuclid.org/journals/annals-of-mathematical-statistics/volume-41/issue-1/A-Maximization-Technique-Occurring-in-the-Statistical-Analysis-of/10.1214/aoms/1177697196.full
    title: "Project Euclid: A Maximization Technique Occurring in the Statistical Analysis of Probabilistic Functions of Markov Chains"
---

## What happened
In February 1970, Leonard E. Baum, Ted Petrie, George Soules, and Norman Weiss—affiliated with the Institute for Defense Analyses, the California Institute of Technology, and Columbia University—published "A Maximization Technique Occurring in the Statistical Analysis of Probabilistic Functions of Markov Chains" in *The Annals of Mathematical Statistics* (Vol. 41, No. 1, pp. 164–171). They studied models in which an unobservable chain of states transitions step by step and emits observable outputs with given probabilities, later called hidden Markov models. They proved that repeatedly re-estimating the transition and emission probabilities increases the likelihood of the observed data at every step until reaching a stationary point.

## Why it matters
Later known as the Baum-Welch algorithm, this iterative procedure let computers fit hidden-state sequence models directly from raw data, powering statistical speech recognition, part-of-speech tagging, and machine translation alignment for decades.
