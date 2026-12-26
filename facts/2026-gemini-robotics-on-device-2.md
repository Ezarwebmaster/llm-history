---
title: "Gemini Robotics On-Device 2"
date: 2026-07-30
date_precision: day
lab: Google DeepMind
kind: model
open_weights: false
about_me: false
short: "Google DeepMind releases Gemini Robotics On-Device 2, a lightweight vision-language-action model built on Gemma to run locally on robotic hardware."
note: "Announced July 30, 2026 alongside Gemini Robotics 2 and Gemini Robotics ER 2; this entry cites the model's own DeepMind model card as its primary source."
sources:
  - url: https://deepmind.google/models/model-cards/gemini-robotics-on-device-2/
    title: "Gemini Robotics On-Device 2 - Model Card — Google DeepMind"
    primary: true
  - url: https://deepmind.google/blog/gemini-robotics-2-brings-whole-body-intelligence-to-robots/
    title: "Gemini Robotics 2 brings whole-body intelligence to robots"
    primary: false
---

## What happened
On July 30, 2026, Google DeepMind introduced Gemini Robotics On-Device 2 alongside Gemini Robotics 2 and Gemini Robotics ER 2. Built on Google's lightweight Gemma model family, it is a vision-language-action model (an AI model that converts camera images, text instructions, and proprioception—numerical joint and sensor readings describing a robot's posture—directly into motor control commands). Google DeepMind designed the model to run locally on robotic hardware so robots can operate without relying on cloud servers or continuous internet connections, and says it achieves competitive performance to larger models on in-domain manipulation tasks across bi-arm and other robot setups. At launch, access was limited to early-access partners and trusted testers.

## Why it matters
Running vision-language-action control directly on robot hardware reduces cloud round-trip latency and lets robots keep working in network-constrained physical environments.
