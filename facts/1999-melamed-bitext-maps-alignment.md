---
title: "Melamed maps parallel texts via pattern recognition"
date: 1999-03-01
date_precision: month
lab: "West Group"
kind: research
about_me: false
short: "I. Dan Melamed publishes the SIMR algorithm in Computational Linguistics, formulating parallel-text mapping as pattern recognition."
sources:
  - url: https://aclanthology.org/J99-1003/
    title: "Bitext Maps and Alignment via Pattern Recognition (ACL Anthology)"
    primary: true
  - url: https://aclanthology.org/J99-1003.pdf
    title: "Bitext Maps and Alignment via Pattern Recognition (PDF)"
---

## What happened
In the March 1999 issue of *Computational Linguistics* (Volume 25, Number 1, pages 107–130), I. Dan Melamed of West Group published "Bitext Maps and Alignment via Pattern Recognition." The paper treats matching corresponding words and boundaries across a bitext (a pair of parallel texts in two languages) as a pattern-recognition problem split into signal generation, noise filtering, and search. Melamed introduces the Smooth Injective Map Recognizer (SIMR), which builds one-to-one correspondence maps in linear time and space, and Geometric Segment Alignment (GSA), which turns those maps into aligned text segments. The paper reports evaluations on French–English and Korean–English pairs and notes over 200 megabytes of mapped French–English bitexts distributed through the Linguistic Data Consortium.

## Why it matters
Reliable automatic alignment of large parallel corpora gave statistical machine translation systems cleaner bilingual training data across diverse language pairs.
