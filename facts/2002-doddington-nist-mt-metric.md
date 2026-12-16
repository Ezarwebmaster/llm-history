---
title: "Doddington's NIST score for machine translation"
date: 2002-03-01
date_precision: month
lab: NIST
kind: research
about_me: false
short: "George Doddington of NIST presents a variant of IBM's BLEU that weights rarer word sequences more heavily, adopted to score DARPA translation research."
sources:
  - url: https://aclanthology.org/www.mt-archive.info/00/HLT-2002-Doddington.pdf
    title: "Automatic Evaluation of Machine Translation Quality Using N-gram Co-Occurrence Statistics"
    primary: true
  - url: https://listserv.linguistlist.org/pipermail/linguist/2002-February/015668.html
    title: "LINGUIST List 13.332: HLT 2002, Human Language Technology Conference, March 24-27, 2002"
note: "The paper itself prints no date; its file on the ACL Anthology's MT archive places it in HLT 2002, which LINGUIST List dates to March 24-27, 2002, in San Diego."
---

## What happened
At the Human Language Technology conference in San Diego in March 2002, George Doddington of the US National Institute of Standards and Technology (NIST) tested IBM's BLEU method, which scores a machine translation by counting the short word sequences it shares with human reference translations. On DARPA test sets from 1994 and 2001, he found strong agreement with human judgments of machine output, but much weaker agreement among professional human translations. NIST then changed the formula: it averages the counts instead of multiplying them, gives more weight to rarer, more informative word sequences, and softens the penalty for short output.

## Why it matters
The paper says DARPA commissioned NIST to build this scoring tool and that it became the primary measure for its TIDES translation research. It also found that such automatic scores track machine output better than they rank skilled human translators.
