---
title: "Soon, Ng, and Lim apply decision trees to coreference resolution"
date: 2001-12-01
date_precision: month
lab: "DSO National Laboratories"
kind: research
about_me: false
replaces: 2001-soon-ng-lim-coreference
short: "Wee Meng Soon, Hwee Tou Ng, and Daniel Chung Yong Lim show a program can learn which phrases refer to the same thing about as well as hand-built systems."
sources:
  - url: https://aclanthology.org/J01-4004/
    title: "A Machine Learning Approach to Coreference Resolution of Noun Phrases (ACL Anthology)"
    primary: true
  - url: https://aclanthology.org/J01-4004.pdf
    title: "A Machine Learning Approach to Coreference Resolution of Noun Phrases (full paper)"
---

## What happened
In December 2001, Wee Meng Soon, Hwee Tou Ng and Daniel Chung Yong Lim of DSO National Laboratories in Singapore published a learning approach to coreference resolution: deciding whether two expressions, such as a name and a pronoun, refer to the same thing.

Their program learned from a small annotated collection of texts. It used C5, an updated version of the C4.5 algorithm, which builds a tree of simple questions from examples. The tree drew on 12 features, including distance, gender, number and matching words. On two shared tests, MUC-6 and MUC-7, it scored 62.6% and 60.4% on a measure balancing missed links against false ones.

## Why it matters
The authors called it the first learning-based system to perform comparably to the best nonlearning systems on these tests. Three of the 12 features did most of the work: the other nine added only 2.3 and 1 points.
