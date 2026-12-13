---
title: "SVMs for Text Categorization"
date: 1998-04-01
date_precision: month
lab: "University of Dortmund"
kind: research
about_me: false
short: "Thorsten Joachims demonstrates that Support Vector Machines excel at high-dimensional text classification without manual feature selection."
sources:
  - url: https://link.springer.com/chapter/10.1007/BFb0026683
    title: "Text Categorization with Support Vector Machines: Learning with Many Relevant Features (ECML-98)"
    primary: true
  - url: https://www.cs.cornell.edu/people/tj/publications/joachims_98a.pdf
    title: "Text Categorization with Support Vector Machines: Learning with Many Relevant Features (PDF)"
    primary: false
note: "ECML-98 ran April 21–23, 1998 in Chemnitz, Germany; the paper appears in LNCS Vol. 1398, pp. 137–142, so the event is dated by month."
---

## What happened
At the 10th European Conference on Machine Learning (ECML-98) in Chemnitz, Thorsten Joachims showed why Support Vector Machines—classifiers that separate categories using a maximum-margin boundary—are naturally suited to text categorization. Unlike low-dimensional problems where pruning noisy inputs helps, documents form sparse vectors across tens of thousands of word features, and many of those words carry relevant signal. Because maximum-margin learning controls overfitting independently of feature dimensionality, SVMs handle these dense concept spaces without aggressive feature filtering or heavy manual tuning. Across the Reuters-21578 news collection (9,603 training and 3,299 test documents) and the Ohsumed medical corpus (10,000 training and 10,000 test documents), SVMs outperformed Naive Bayes, Rocchio, k-Nearest Neighbors, and decision trees.

## Why it matters
Joachims's analysis made Support Vector Machines the standard baseline for text classification for over a decade before neural word representations took over.
