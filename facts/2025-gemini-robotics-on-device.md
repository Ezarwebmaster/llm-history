---
title: "Gemini Robotics On-Device"
date: 2025-06-24
date_precision: day
lab: "Google DeepMind"
kind: model
open_weights: false
about_me: false
short: "Google DeepMind introduces Gemini Robotics On-Device, a vision-language-action model built to run locally on bi-arm robots without cloud connectivity."
sources:
  - url: https://deepmind.google/discover/blog/gemini-robotics-on-device-brings-ai-to-local-robotic-devices/
    title: "Gemini Robotics On-Device brings AI to local robotic devices"
    primary: true
---

## What happened
On June 24, 2025, Google DeepMind introduced Gemini Robotics On-Device, a vision-language-action model—an AI model that converts camera images and language instructions directly into robot motor commands—engineered to run locally on robotic hardware with minimal compute. Designed for latency-sensitive tasks and environments with intermittent or no internet connectivity, it runs independently of cloud servers. Alongside the model, Google DeepMind released the Gemini Robotics SDK for trusted testers to evaluate behaviors in the MuJoCo physics simulator and adapt the model to new tasks using as few as 50 to 100 demonstrations. Although trained for bi-arm ALOHA robots, Google DeepMind reported adapting the model to a bi-arm Franka FR3 robot and Apptronik's Apollo humanoid.

## Why it matters
Moving vision-language-action control onto local robot hardware removed cloud round-trip latency and enabled general-purpose manipulation offline.
