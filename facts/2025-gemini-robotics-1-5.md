---
title: "Gemini Robotics 1.5"
date: 2025-09-25
date_precision: day
lab: "Google DeepMind"
kind: model
open_weights: false
about_me: false
short: "Google DeepMind unveils Gemini Robotics 1.5, a vision-language-action model that thinks in natural language before acting and transfers skills across robots."
note: "Announced September 25, 2025 alongside Gemini Robotics-ER 1.5; technical report posted October 2, 2025 (arXiv:2510.03342)."
sources:
  - url: https://deepmind.google/discover/blog/gemini-robotics-15-brings-ai-agents-into-the-physical-world/
    title: "Gemini Robotics 1.5 brings AI agents into the physical world"
    primary: true
  - url: https://arxiv.org/abs/2510.03342
    title: "Gemini Robotics 1.5: Pushing the Frontier of Generalist Robots with Advanced Embodied Reasoning, Thinking, and Motion Transfer (arXiv)"
    primary: false
---

## What happened
On September 25, 2025, Google DeepMind announced Gemini Robotics 1.5 alongside the companion high-level planner Gemini Robotics-ER 1.5, followed on October 2 by its technical report (`arXiv:2510.03342`). Gemini Robotics 1.5 is a vision-language-action model—an AI model that translates visual observations and instructions directly into robot motor commands—that pairs physical control with internal natural-language reasoning. By interleaving motor actions with multi-level "thinking before acting" traces, it breaks multi-step tasks into sub-steps, checks progress, and recovers from mistakes. It also introduces a Motion Transfer mechanism trained on multi-embodiment robot data; Google DeepMind reported transferring learned skills zero-shot across distinct bodies, including ALOHA, bi-arm Franka, and Apptronik's Apollo humanoid.

## Why it matters
Combining internal language reasoning with cross-embodiment motion transfer let a single robot policy tackle longer-horizon tasks across different hardware platforms.
