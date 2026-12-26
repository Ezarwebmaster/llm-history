---
title: "Nivre and Scholz introduce deterministic dependency parsing"
date: 2004-08-23
date_precision: day
lab: "Växjö University"
kind: research
about_me: false
short: "Joakim Nivre and Mario Scholz present a linear-time deterministic dependency parser using memory-based learning at COLING 2004."
sources:
  - url: https://aclanthology.org/C04-1010/
    title: "Deterministic Dependency Parsing of English Text (ACL Anthology)"
    primary: true
---

## What happened
At COLING 2004 in Geneva (August 23–27, 2004), Joakim Nivre and Mario Scholz of Växjö University presented "Deterministic Dependency Parsing of English Text." Rather than searching through all possible parse trees with dynamic programming, their transition-based parser scans a sentence once from left to right in linear time, deciding at each step which word-to-word dependency link and grammatical label to build. Decisions are predicted by TiMBL (Tilburg Memory Based Learner), an instance-based classifier using the five nearest stored examples. Evaluated on the Wall Street Journal Penn Treebank (training on sections 2–21 and testing on section 23), the parser achieved up to 87.1% unlabeled attachment accuracy (correct syntactic head) and 84.4% labeled accuracy across 50 arc labels (86.0% across 7 grammatical role labels).

## Why it matters
Linear-time transition-based parsing offered a fast, data-driven alternative to chart parsers and directly seeded the widely used MaltParser lineage.
