---
title: "Gemini Robotics-ER 1.5"
date: 2025-09-25
date_precision: day
lab: "Google DeepMind"
kind: model
open_weights: false
about_me: false
short: "Google DeepMind releases Gemini Robotics-ER 1.5 via Google AI Studio and the Gemini API for spatial reasoning, planning, and tool use."
specs:
  context: "1,048,576 input, 65,536 output tokens"
note: "Announced September 25, 2025 alongside Gemini Robotics 1.5 (covered separately); technical report posted October 2, 2025 (arXiv:2510.03342). The gemini-robotics-er-1.5-preview endpoint was later deprecated and superseded by ER 1.6 and ER 2."
sources:
  - url: https://developers.googleblog.com/building-the-next-generation-of-physical-agents-with-gemini-robotics-er-15/
    title: "Building the next generation of physical agents with Gemini Robotics-ER 1.5"
    primary: true
  - url: https://deepmind.google/discover/blog/gemini-robotics-15-brings-ai-agents-into-the-physical-world/
    title: "Gemini Robotics 1.5 brings AI agents into the physical world"
    primary: false
  - url: https://arxiv.org/abs/2510.03342
    title: "Gemini Robotics 1.5: Pushing the Frontier of Generalist Robots with Advanced Embodied Reasoning, Thinking, and Motion Transfer (arXiv)"
    primary: false
---

## What happened
On September 25, 2025, Google DeepMind launched Gemini Robotics-ER 1.5 (`gemini-robotics-er-1.5-preview`) alongside Gemini Robotics 1.5, making an embodied reasoning model broadly available to developers in preview through Google AI Studio and the Gemini API. Rather than driving motors directly, it acts as a high-level vision-language planner that interprets images, video, audio, and text to break complex instructions into sequential steps, generate 2D pointing coordinates, and track task progress. It introduces native digital tool calling—allowing a robot to query Google Search for external rules such as local recycling guidelines—and can invoke custom functions or vision-language-action models (policies that map visuals to motor commands). Google DeepMind evaluated it across 15 academic benchmarks, including ERQA and Point-Bench.

## Why it matters
Opening a tool-calling embodied reasoning planner through standard developer APIs let robotics teams combine live web knowledge and multi-step planning with their own hardware controllers.
