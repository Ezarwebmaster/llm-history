---
title: "One extra sentence trips up reading comprehension systems at EMNLP"
date: 2017-09-01
date_precision: month
lab: Stanford University
kind: research
about_me: false
short: "Robin Jia and Percy Liang showed how a distracting sentence could change a system’s answer even when the correct answer stayed the same."
sources:
  - url: https://aclanthology.org/D17-1215/
    title: "Adversarial Examples for Evaluating Reading Comprehension Systems"
    primary: true
  - url: https://aclanthology.org/D17-1215.pdf
    title: "EMNLP proceedings paper, Figure 1"
---

## What happened
In the September 2017 EMNLP proceedings, Robin Jia and Percy Liang reported a twist on SQuAD, a test where systems answer questions by picking words from a passage. They added a sentence designed to lure a system into picking the wrong words. Across 16 systems, the average F1 score, which measures how closely the chosen words match a reference answer, fell from 75% to 36%.

## Why it matters
One question asked which quarterback was 38 in Super Bowl XXXIII. A system correctly picked John Elway. After the researchers added a line about Jeff Dean wearing number 37 in a different game, it picked Dean. The switch exposed a weakness that the original correct answer had hidden.
