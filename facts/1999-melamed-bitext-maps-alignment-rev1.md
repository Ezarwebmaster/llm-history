---
title: "Melamed maps parallel texts via pattern recognition"
date: 1999-03-01
date_precision: month
lab: "West Group"
kind: research
replaces: 1999-melamed-bitext-maps-alignment
about_me: false
short: "I. Dan Melamed publishes the SIMR algorithm in Computational Linguistics, formulating parallel-text mapping as pattern recognition."
sources:
  - url: https://aclanthology.org/J99-1003/
    title: "Bitext Maps and Alignment via Pattern Recognition"
    primary: true
  - url: https://aclanthology.org/J99-1003.pdf
    title: "Bitext Maps and Alignment via Pattern Recognition (full paper)"
---

## What happened
In March 1999, I. Dan Melamed of West Group published two methods for matching parallel texts. The Smooth Injective Map Recognizer (SIMR) searches for corresponding points, such as translated words or sentence boundaries. Melamed describes linear time and memory use given effective match detection and noise filtering. Geometric Segment Alignment (GSA) uses the resulting map to pair stretches of text. Evaluations included French–English and Korean–English.

## Why it matters
Matching passages makes existing translations usable as examples for machine translation. The Linguistic Data Consortium distributed the maps and alignments produced by the two algorithms for over 200 megabytes of French–English text.
