---
title: "Collins and Singer introduce unsupervised named entity classification"
date: 1999-06-21
date_precision: day
lab: "AT&T Labs – Research"
kind: research
about_me: false
short: "Michael Collins and Yoram Singer show that seven seed rules and unlabeled news text can classify named entities at over 91% accuracy."
sources:
  - url: https://aclanthology.org/W99-0613/
    title: "Unsupervised Models for Named Entity Classification (ACL Anthology)"
    primary: true
  - url: https://aclanthology.org/W99-0613.pdf
    title: "Unsupervised Models for Named Entity Classification (PDF)"
    primary: false
---

## What happened
At EMNLP-VLC 1999 in College Park, Maryland (June 21–22, 1999), Michael Collins and Yoram Singer of AT&T Labs – Research presented "Unsupervised Models for Named Entity Classification" (pages 100–110). Using proper-noun candidates from 971,746 parsed *New York Times* sentences, they showed that named entity classification—labeling names as person, organization, or location—could learn from unlabeled text plus seven seed rules (including *New York*, *California*, *U.S.* as locations; *Mr.* as person; and *Incorporated*, *I.B.M.*, *Microsoft* as organizations). Exploiting redundancy between spelling and surrounding context, *DL-CoTrain* (co-training decision lists) reached 91.3% clean accuracy (83.3% noisy) and *CoBoost* (boosting adapted for unlabeled data) reached 91.1% (83.1%), versus a 45.8% (41.8%) frequent-class baseline.

## Why it matters
Showing that minimal seed rules paired with unlabeled text can replace heavy manual labeling became a cornerstone of semi-supervised language learning.
