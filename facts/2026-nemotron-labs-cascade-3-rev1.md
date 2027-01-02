---
title: "Nemotron-Labs Cascade-3"
date: 2026-12-18
date_precision: day
lab: NVIDIA
kind: model
open_weights: true
about_me: false
replaces: 2026-nemotron-labs-cascade-3
short: "NVIDIA releases Nemotron-Labs Cascade-3, an open model with about 30B parameters, of which about 3B are active at a time, aimed at agentic coding."
specs:
  parameters: "About 30B total, about 3B active"
sources:
  - url: https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/
    title: "Nemotron-Labs Cascade-3 (NVIDIA Research blog)"
    primary: true
  - url: https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B
    title: "Nemotron-Labs-Cascade-3-30B-A3B (model card)"
    primary: true
---

## What happened
On December 18, 2026, NVIDIA published Nemotron-Labs Cascade-3. It is a mixture-of-experts model: only part of the network, about 3B of some 30B parameters, works on each token, or piece of text. It starts from the same Nemotron 3 Nano base model as Nemotron-Cascade 2, then trains further by trial and reward and by learning from teacher models. NVIDIA says it built nearly one million environments and tasks covering software engineering, terminal use, front-end coding, cybersecurity and 3D creation. The model card reports 75.7 on SWE-bench Verified, a test of fixing real software bugs. The weights are released under the OpenMDW License Agreement, version 1.1.

## Why it matters
Developers can download a model built for coding agents. NVIDIA calls its agentic coding "best-in-class", but its own table lists two rivals with higher SWE-bench Verified scores.
