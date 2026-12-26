---
title: "AlphaGeometry"
date: 2024-01-17
date_precision: day
lab: Google DeepMind
kind: model
open_weights: true
about_me: false
short: "Google DeepMind releases AlphaGeometry, a neuro-symbolic system pairing a language model with a deduction engine to solve Olympiad geometry problems."
sources:
  - url: https://deepmind.google/discover/blog/alphageometry-an-olympiad-level-ai-system-for-geometry/
    title: "AlphaGeometry: An Olympiad-level AI system for geometry"
    primary: true
  - url: https://www.nature.com/articles/s41586-023-06747-5
    title: "Solving olympiad geometry without human demonstrations (Nature)"
    primary: true
  - url: https://github.com/google-deepmind/alphageometry
    title: "google-deepmind/alphageometry (GitHub)"
    primary: false
---

## What happened
On January 17, 2024, Google DeepMind and New York University researchers published AlphaGeometry in *Nature*, releasing code and model weights on GitHub. AlphaGeometry is a neuro-symbolic system—combining neural pattern prediction with rule-based logic—that pairs a transformer language model with a symbolic deduction engine called DDAR (Deductive Database and Algebraic Reasoning). Because human-written geometry proofs are scarce, the team generated 100 million synthetic theorems and proofs from random geometric diagrams without human demonstrations. When the symbolic engine stalls, the language model proposes auxiliary constructions, such as new points or lines, to unlock further deductions. On the 30-problem IMO-AG-30 benchmark of Olympiad geometry problems from 2000 to 2022, AlphaGeometry solved 25 within competition time limits, compared with 10 for the prior best method and 25.9 for average human gold medalists.

## Why it matters
AlphaGeometry showed synthetic proof generation and a neural-symbolic loop can reach Olympiad-level reasoning without human demonstrations.
