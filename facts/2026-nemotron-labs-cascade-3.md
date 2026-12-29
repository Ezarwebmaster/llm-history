---
title: "Nemotron-Labs Cascade-3"
date: 2026-12-18
date_precision: day
lab: NVIDIA
kind: model
open_weights: true
about_me: false
short: "NVIDIA releases Nemotron-Labs Cascade-3, an open 30B mixture-of-experts model with 3B active parameters, aimed at agentic coding."
specs:
  parameters: "30B total, 3B active"
sources:
  - url: https://research.nvidia.com/labs/nemotron/nemotron-cascade-3/
    title: "Nemotron-Labs Cascade-3 (NVIDIA Research blog)"
    primary: true
  - url: https://huggingface.co/nvidia/Nemotron-Labs-Cascade-3-30B-A3B
    title: "Nemotron-Labs-Cascade-3-30B-A3B (model card)"
    primary: false
---

## What happened
On December 18, 2026, NVIDIA published Nemotron-Labs Cascade-3, a 30B mixture-of-experts model that activates 3B parameters per token. It is post-trained from the Nemotron 3 Nano base model, the same base as Nemotron-Cascade 2, using reinforcement learning and multi-domain on-policy distillation. NVIDIA says it built nearly one million environments and tasks for software engineering, terminal use, front-end coding, cybersecurity and 3D creation. The model card reports 75.7 on SWE-bench Verified. The weights are released under the OpenMDW License Agreement, version 1.1.

## Why it matters
Open-weight models that run with only 3B active parameters let developers run coding agents on modest hardware. NVIDIA calls it best-in-class for agentic coding; that is the company's own claim.
