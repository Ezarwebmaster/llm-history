---
title: "Cortes and Vapnik introduce Support-Vector Networks"
date: 1995-09-01
date_precision: month
lab: "AT&T Bell Laboratories"
kind: research
about_me: false
short: "Corinna Cortes and Vladimir Vapnik publish Support-Vector Networks in Machine Learning, establishing soft-margin Support Vector Machines."
sources:
  - url: https://link.springer.com/article/10.1007/BF00994018
    title: "Support-Vector Networks (Machine Learning)"
    primary: true
---

## What happened
In September 1995, Corinna Cortes and Vladimir Vapnik at AT&T Bell Laboratories published "Support-Vector Networks" in *Machine Learning* (volume 20, issue 3, pages 273–297). Earlier optimal-margin classifiers required data classes to be cleanly separable by a flat boundary. Cortes and Vapnik extended the method to noisy, overlapping data by introducing soft-margin optimization—using slack variables to allow controlled errors while keeping the separation margin between classes as wide as possible—and pairing it with kernel functions, mathematical mappings that transform inputs into higher-dimensional spaces where non-linear patterns become linearly separable. Tested on handwritten digit optical character recognition including USPS digits, a third-degree polynomial support-vector network reached a 4.0% error rate.

## Why it matters
Support Vector Machines became a cornerstone of statistical machine learning, widely used for text classification, parsing, and speech recognition before deep neural networks took over.
