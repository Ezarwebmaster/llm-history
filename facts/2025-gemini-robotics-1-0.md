---
title: "Gemini Robotics 1.0"
date: 2025-03-12
date_precision: day
lab: "Google DeepMind"
kind: model
open_weights: false
about_me: false
short: "Google DeepMind introduces Gemini Robotics (1.0), a Gemini 2.0-based vision-language-action model that outputs physical robot actions directly."
note: "Introduced on March 12, 2025 as Gemini Robotics alongside Gemini Robotics-ER (covered separately); later referred to as 1.0."
sources:
  - url: https://deepmind.google/discover/blog/gemini-robotics-brings-ai-into-the-physical-world/
    title: "Gemini Robotics brings AI into the physical world"
    primary: true
  - url: https://arxiv.org/abs/2503.20020
    title: "Gemini Robotics: Bringing AI into the Physical World (arXiv)"
    primary: false
---

## What happened
On March 12, 2025, Google DeepMind announced Gemini Robotics (1.0), a vision-language-action model—an AI model that maps camera images and language instructions directly to motor commands—built on Gemini 2.0, followed on March 25 by its technical report (`arXiv:2503.20020`). Trained on thousands of hours of teleoperated dual-arm ALOHA 2 demonstrations alongside web, code, and visual question-answering data, it pairs a cloud reasoning backbone with a local action decoder. By predicting action chunks, it reaches a 50 Hz control frequency (50 updates per second) with under 160 ms backbone latency. Google DeepMind reported adapting to new tasks from as few as 100 demonstrations and transferring across embodiments, including bi-arm Franka arms and Apptronik's Apollo humanoid.

## Why it matters
Gemini Robotics brought Gemini 2.0's multimodal foundation into real-time physical control across diverse robotic arms and humanoids.
