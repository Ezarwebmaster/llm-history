---
title: "CAST tests whether synthetic voices stress the right word"
date: 2026-04-12
date_precision: day
lab: "Hebrew University & IBM Research"
kind: research
about_me: false
short: "The CAST test asks speech systems to read the same sentence twice, shifting emphasis to fit two different conversations."
sources:
  - url: https://arxiv.org/abs/2604.10580
    title: "Knowing What to Stress: A Discourse-Conditioned Text-to-Speech Benchmark"
    primary: true
  - url: https://arxiv.org/pdf/2604.10580
    title: "CAST paper, Figure 1 and Table 3"
---

## What happened
On April 12, 2026, Arnon Turetzky and colleagues at the Hebrew University of Jerusalem and IBM Research submitted a paper introducing CAST. One example uses the sentence “The manager booked the flight.” If someone thought the assistant made the booking, the speaker should stress “manager.” If someone thought the booking was for a hotel, the emphasis shifts to “flight.”

The team tested 113 such pairs. An automated judge checked that each reading emphasized the intended word and left the other candidate unstressed. Given context alone, even the best systems tested got both readings right on just 3.5% of pairs.

## Why it matters
Text models could usually identify which word deserved emphasis. Asking a voice to say the sentence both ways exposed how often that choice got lost in speech.
