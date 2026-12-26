---
title: "Gemini Robotics-ER 1.0"
date: 2025-03-12
date_precision: day
lab: "Google DeepMind"
kind: model
open_weights: false
about_me: false
short: "Google DeepMind introduces Gemini Robotics-ER (1.0), an embodied reasoning model extending Gemini 2.0 with 3D spatial perception and zero-shot robot control."
note: "Introduced on March 12, 2025 as Gemini Robotics-ER alongside Gemini Robotics (covered separately); later referred to as 1.0."
sources:
  - url: https://arxiv.org/abs/2503.20020
    title: "Gemini Robotics: Bringing AI into the Physical World (arXiv)"
    primary: true
  - url: https://deepmind.google/discover/blog/gemini-robotics-brings-ai-into-the-physical-world/
    title: "Gemini Robotics brings AI into the physical world"
    primary: false
  - url: https://github.com/embodiedreasoning/ERQA
    title: "Embodied Reasoning Question Answer (ERQA) Benchmark"
    primary: false
---

## What happened
On March 12, 2025, Google DeepMind unveiled Gemini Robotics-ER (Embodied Reasoning, 1.0) alongside Gemini Robotics, detailing both in its March 25 technical report (`arXiv:2503.20020`). Built on Gemini 2.0, Gemini Robotics-ER acts as a high-level spatial and temporal reasoning engine rather than emitting low-level motor torques itself. It performs object detection, pointing, 3D bounding-box estimation, trajectory and grasp prediction, and multi-view correspondence across camera feeds. Roboticists can connect it to existing low-level controllers via zero-shot code generation or few-shot in-context examples. Google DeepMind released early access to trusted testers—including Agile Robots, Agility Robotics, Apptronik, Boston Dynamics, and Enchanted Tools—alongside ERQA, an open-source benchmark of 400 multiple-choice questions testing embodied reasoning.

## Why it matters
Separating high-level 3D spatial reasoning from low-level actuation let robotics teams pair foundation models with existing hardware controllers.
