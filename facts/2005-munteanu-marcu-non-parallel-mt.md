---
title: "Munteanu and Marcu mine parallel sentences from non-parallel corpora"
date: 2005-12-01
date_precision: month
lab: USC Information Sciences Institute
kind: research
about_me: false
short: "Munteanu and Marcu show a maximum entropy classifier can extract parallel sentences from comparable news corpora to improve machine translation."
sources:
  - url: https://aclanthology.org/J05-4003/
    title: "Improving Machine Translation Performance by Exploiting Non-Parallel Corpora (ACL Anthology)"
    primary: true
---

## What happened
In December 2005, *Computational Linguistics* (Vol. 31, No. 4, pp. 477–504) published "Improving Machine Translation Performance by Exploiting Non-Parallel Corpora" by Dragos Stefan Munteanu and Daniel Marcu of the USC Information Sciences Institute. Because high-quality parallel texts—documents containing sentence-by-sentence translations—are scarce outside domains like parliamentary records, they developed an automated pipeline to mine translation pairs from comparable corpora (news collections covering the same events in different languages without being direct translations). Using word-alignment and lexical-overlap features inside a maximum entropy classifier (a probabilistic linear model), they extracted parallel sentences from large Arabic, Chinese, and English news collections. Adding those mined pairs improved statistical machine translation quality measured by BLEU scores and allowed systems to be bootstrapped from small parallel seed sets.

## Why it matters
Mining parallel training pairs from abundant comparable text relaxed a major data bottleneck in statistical machine translation for low-resource languages and news domains.
