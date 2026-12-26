---
title: "McCallum, Freitag, and Pereira introduce MEMMs"
date: 2000-06-29
date_precision: day
lab: "Just Research & AT&T Labs"
kind: research
about_me: false
short: "McCallum, Freitag, and Pereira introduce Maximum Entropy Markov Models, enabling sequence labelers to use rich, overlapping text features."
sources:
  - url: https://dblp.org/rec/conf/icml/McCallumFP00.html
    title: "Maximum Entropy Markov Models for Information Extraction and Segmentation (DBLP / ICML 2000)"
    primary: true
  - url: https://icml.cc/Conferences/2000/
    title: "17th International Conference on Machine Learning (ICML 2000)"
    primary: false
---

## What happened
At ICML 2000 (June 29 to July 2, 2000, Stanford University), Andrew McCallum and Dayne Freitag (Just Research) and Fernando Pereira (AT&T Labs – Research) introduced Maximum Entropy Markov Models (MEMMs), pages 591–598 of the proceedings. Unlike Hidden Markov Models, which model the joint probability of words and labels under strict independence assumptions, an MEMM directly models the conditional probability of the next state given the current state and observation. Using exponential (maximum entropy) classifiers, the model incorporates arbitrary, overlapping text features such as capitalization, formatting, and word patterns. Tested on segmenting 38 files from seven Usenet multi-part FAQ collections, MEMMs delivered strong gains over baseline models, including doubling precision on extraction tasks.

## Why it matters
MEMMs brought discriminative, feature-rich modeling to sequence labeling and motivated Conditional Random Fields a year later to fix their local-normalization label bias problem.
